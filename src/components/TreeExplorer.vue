<template>
  <section class="tree-explorer-shell">
    <ag-grid-vue
      class="ag-theme-alpine"
      style="width: 100%"
      :rowData="rowData"
      :columnDefs="columnDefs"
      :defaultColDef="defaultColDef"
      :treeData="true"
      :getDataPath="getDataPath"
      :getRowId="getRowId"
      :autoGroupColumnDef="autoGroupColumnDef"
      :groupDefaultExpanded="-1"
      :deltaRowDataMode="true"
      :suppressAnimationFrame="true"
      :suppressColumnMoveAnimation="true"
      :animateRows="true"
      :rowSelection="{ mode: 'singleRow' }"
      :theme="'legacy'"
      :domLayout="'autoHeight'"
    />
  </section>
</template>

<script lang="ts" setup>
import { computed, onMounted, ref } from 'vue'
import { AgGridVue } from 'ag-grid-vue3'

import 'ag-grid-community/styles/ag-grid.css'
import 'ag-grid-community/styles/ag-theme-alpine.css'

import {
  ModuleRegistry,
  AllCommunityModule,
  type ColDef,
  type ValueGetterParams,
  type IRowNode
} from 'ag-grid-community'
import { RowGroupingModule, TreeDataModule } from 'ag-grid-enterprise'
ModuleRegistry.registerModules([AllCommunityModule, RowGroupingModule, TreeDataModule])

import TreeStore from '../lib/TreeStore'
import type { Id, TreeNodeBase } from '../lib/types'

type ExplorerRow = TreeNodeBase & {
  category?: 'Группа' | 'Элемент' 
}

const baseTree: TreeNodeBase[] = [
  { id: 1, parent: null, label: 'Айтем 1' },
  { id: '91064cee', parent: 1, label: 'Айтем 2' },
  { id: 3, parent: 1, label: 'Айтем 3' },
  { id: 4, parent: '91064cee', label: 'Айтем 4' },
  { id: 5, parent: '91064cee', label: 'Айтем 5' },
  { id: 6, parent: '91064cee', label: 'Айтем 6' },
  { id: 7, parent: 4, label: 'Айтем 7' },
  { id: 8, parent: 4, label: 'Айтем 8' }
]


const store = new TreeStore<TreeNodeBase>(baseTree)
const rowData = ref<ExplorerRow[]>([])

const idMap = computed(() => {
  const map = new Map<Id, TreeNodeBase>()
  store.getAll().forEach(item => map.set(item.id, item))
  return map
})



const getDataPath = (data: ExplorerRow): string[] => {

  const path: string[] = []
  const visited = new Set<Id>() // Защита от циклических ссылок
  let currentId: Id | null = data.parent // Начинаем с родителя текущего элемента
  
  // Поднимаемся от элемента к корню
  while (currentId !== null) {
    if (visited.has(currentId)) {
      console.warn('Обнаружен цикл в данных:', currentId)
      break
    }
    visited.add(currentId)
    
    const parent = idMap.value.get(currentId) // поиск родителя
    if (!parent) break
    
    path.unshift(String(parent.label))  // Добавляем в начало массива
    currentId = parent.parent // Переходим к родителю родителя
  }
  
  path.push(String(data.label)) // Добавляем элемент в конец
  

  return path
}

const categoryCache = new Map<Id, 'Группа' | 'Элемент'>()

const getCategory = (id: Id): 'Группа' | 'Элемент' => {
  if (categoryCache.has(id)) {
    return categoryCache.get(id)!
  }
  
  const hasChildren = store.getChildren(id).length > 0
  const category = hasChildren ? 'Группа' : 'Элемент'
  categoryCache.set(id, category)
  return category
}

const columnDefs = ref<ColDef<ExplorerRow>[]>([
  {
    headerName: '№ п/п',
    width: 90,
    pinned: 'left',
    valueGetter: (p: ValueGetterParams<ExplorerRow>) => {
      const node = p.node as IRowNode<ExplorerRow> | null
      return node?.rowIndex != null ? String(node.rowIndex + 1) : ''
    }
  },
  {
    headerName: 'Категория',
    width: 140,
    valueGetter: (p: ValueGetterParams<ExplorerRow>) => {
      return p.data ? getCategory(p.data.id) : ''
    }
  },
  {
    headerName: 'ID',
    width: 160,
    field: 'id',
    valueGetter: (p: ValueGetterParams<ExplorerRow>) => {
      return p.data ? String(p.data.id) : ''
    }
  }
])

const defaultColDef: ColDef<ExplorerRow> = { 
  resizable: true, 
  sortable: true, 
  filter: true, 
  flex: 1 
}

const autoGroupColumnDef: ColDef<ExplorerRow> = {
  headerName: 'Название',
  minWidth: 300,
  cellRendererParams: {
    suppressCount: true
  }
}

const getRowId = (params: { data: ExplorerRow }) => {
  return String(params.data.id)
}

function initData() {
  rowData.value = store.getAll()
  
  store.getAll().forEach(item => {
    getCategory(item.id) 
  })
}


onMounted(() => {
  initData()
})
</script>
<style>
.tree-explorer-shell {
  width: 100%;
}



.tree-explorer-shell .ag-row-animation {
  transition: transform 100ms linear, opacity 100ms linear;
  will-change: transform, opacity;
}

.tree-explorer-shell .ag-row-position-absolute.ag-row-animation {
  opacity: 0.65;
}

.tree-explorer-shell .ag-row.ag-row-animation:not(.ag-row-position-absolute) {
  opacity: 1;
}
</style>

