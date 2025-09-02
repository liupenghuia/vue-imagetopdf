<template>
  <div class="container">
    <div class="controls">
      <label class="file-input">
        <input type="file" accept="image/*" multiple @change="onFilesSelected" />
        <span>选择图片</span>
      </label>

      <div class="settings">
        <div class="field">
          <label>纸张尺寸</label>
          <select v-model="paperSize">
            <option value="a4">A4 (210 x 297 mm)</option>
            <option value="letter">Letter (8.5 x 11 in)</option>
            <option value="legal">Legal (8.5 x 14 in)</option>
          </select>
        </div>
        <div class="field">
          <label>方向</label>
          <select v-model="orientation">
            <option value="portrait">竖向</option>
            <option value="landscape">横向</option>
          </select>
        </div>
        <div class="field">
          <label>边距 (mm)</label>
          <input type="number" min="0" max="50" v-model.number="marginMm" />
        </div>
        <div class="field">
          <label>适配方式</label>
          <select v-model="fitMode">
            <option value="contain">等比适配(留白)</option>
            <option value="cover">等比铺满(可能裁切)</option>
            <option value="stretch">拉伸铺满</option>
          </select>
        </div>
      </div>

      <button class="export" :disabled="images.length === 0 || exporting" @click="exportPdf">
        {{ exporting ? '导出中...' : '导出 PDF' }}
      </button>
      <button class="clear" :disabled="images.length === 0 || exporting" @click="clearAll">清空</button>
    </div>

    <div class="grid" v-if="images.length">
      <div
        v-for="(img, index) in images"
        :key="img.id"
        class="card"
        draggable="true"
        @dragstart="onDragStart(index)"
        @dragover.prevent
        @drop="onDrop(index)"
      >
        <img :src="img.url" :alt="`image-${index}`" />
        <div class="card-footer">
          <span class="order">#{{ index + 1 }}</span>
          <button class="remove" @click="removeAt(index)">删除</button>
        </div>
      </div>
    </div>

    <p v-else class="placeholder">还没有图片，点击上方“选择图片”进行添加。</p>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import jsPDF from 'jspdf'

interface ImageItem {
  id: string
  file: File
  url: string
}

const images = ref<ImageItem[]>([])
const dragIndex = ref<number | null>(null)

const paperSize = ref<'a4' | 'letter' | 'legal'>('a4')
const orientation = ref<'portrait' | 'landscape'>('portrait')
const marginMm = ref<number>(10)
const fitMode = ref<'contain' | 'cover' | 'stretch'>('contain')
const exporting = ref<boolean>(false)

function onFilesSelected(e: Event) {
  const input = e.target as HTMLInputElement
  if (!input.files) return
  const files = Array.from(input.files)

  for (const file of files) {
    if (!file.type.startsWith('image/')) continue
    const url = URL.createObjectURL(file)
    images.value.push({ id: `${file.name}-${crypto.randomUUID?.() || Math.random()}`, file, url })
  }
  // reset input value to allow re-adding same files
  input.value = ''
}

function onDragStart(index: number) {
  dragIndex.value = index
}

function onDrop(targetIndex: number) {
  if (dragIndex.value === null || dragIndex.value === targetIndex) return
  const list = images.value.slice()
  const [moved] = list.splice(dragIndex.value, 1)
  list.splice(targetIndex, 0, moved)
  images.value = list
  dragIndex.value = null
}

function removeAt(index: number) {
  const [removed] = images.value.splice(index, 1)
  if (removed) URL.revokeObjectURL(removed.url)
}

function clearAll() {
  for (const item of images.value) URL.revokeObjectURL(item.url)
  images.value = []
}

function getPageSizeMm(size: 'a4' | 'letter' | 'legal'): [number, number] {
  switch (size) {
    case 'letter':
      return [215.9, 279.4]
    case 'legal':
      return [215.9, 355.6]
    case 'a4':
    default:
      return [210, 297]
  }
}

async function exportPdf() {
  if (images.value.length === 0) return
  exporting.value = true
  try {
    const [pageWidthMm, pageHeightMm] = getPageSizeMm(paperSize.value)
    const doc = new jsPDF({ orientation: orientation.value, unit: 'mm', format: [pageWidthMm, pageHeightMm] })

    const pageInnerWidth = pageWidthMm - marginMm.value * 2
    const pageInnerHeight = pageHeightMm - marginMm.value * 2

    for (let i = 0; i < images.value.length; i++) {
      const item = images.value[i]
      const dims = await getImageDimensions(item.url)

      const { drawWidth, drawHeight } = computeFit(dims.width, dims.height, pageInnerWidth, pageInnerHeight, fitMode.value)

      const x = marginMm.value + (pageInnerWidth - drawWidth) / 2
      const y = marginMm.value + (pageInnerHeight - drawHeight) / 2

      if (i > 0) doc.addPage([pageWidthMm, pageHeightMm], orientation.value)
      doc.addImage(item.url, inferImageType(item.file), x, y, drawWidth, drawHeight)
    }

    doc.save(`images-${new Date().toISOString().slice(0, 19).replace(/[:T]/g, '-')}.pdf`)
  } catch (err) {
    console.error(err)
    alert('导出失败，请重试。')
  } finally {
    exporting.value = false
  }
}

function inferImageType(file: File): 'JPEG' | 'PNG' | 'WEBP' | 'JPG' {
  if (file.type.includes('png')) return 'PNG'
  if (file.type.includes('webp')) return 'WEBP'
  return 'JPEG'
}

function getImageDimensions(url: string): Promise<{ width: number; height: number }> {
  return new Promise((resolve, reject) => {
    const img = new Image()
    img.onload = () => resolve({ width: img.naturalWidth, height: img.naturalHeight })
    img.onerror = reject
    img.src = url
  })
}

function computeFit(srcW: number, srcH: number, dstW: number, dstH: number, mode: 'contain' | 'cover' | 'stretch') {
  if (mode === 'stretch') return { drawWidth: dstW, drawHeight: dstH }
  const srcRatio = srcW / srcH
  const dstRatio = dstW / dstH
  if (mode === 'contain') {
    if (srcRatio > dstRatio) {
      return { drawWidth: dstW, drawHeight: dstW / srcRatio }
    } else {
      return { drawWidth: dstH * srcRatio, drawHeight: dstH }
    }
  } else {
    // cover
    if (srcRatio > dstRatio) {
      return { drawWidth: dstH * srcRatio, drawHeight: dstH }
    } else {
      return { drawWidth: dstW, drawHeight: dstW / srcRatio }
    }
  }
}
</script>

<style scoped>
.container {
  display: flex;
  flex-direction: column;
  gap: 16px;
  padding: 16px;
}
.controls {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
}
.file-input input[type="file"] {
  position: absolute;
  opacity: 0;
  width: 0.1px;
  height: 0.1px;
}
.file-input span {
  display: inline-block;
  background: #3b82f6;
  color: #fff;
  padding: 8px 12px;
  border-radius: 6px;
  cursor: pointer;
}
.settings {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}
.field {
  display: flex;
  flex-direction: column;
  gap: 4px;
  min-width: 140px;
}
.field label {
  font-size: 12px;
  color: #555;
}
.export {
  background: #16a34a;
  color: #fff;
  padding: 8px 12px;
  border-radius: 6px;
}
.clear {
  background: #ef4444;
  color: #fff;
  padding: 8px 12px;
  border-radius: 6px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 12px;
}
.card {
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  overflow: hidden;
  background: #fff;
}
.card img {
  width: 100%;
  height: 160px;
  object-fit: cover;
  display: block;
}
.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 6px 8px;
}
.remove {
  background: #f59e0b;
  color: #fff;
  padding: 4px 8px;
  border-radius: 6px;
}
.placeholder {
  color: #666;
}
</style> 