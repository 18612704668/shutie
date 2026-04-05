<script setup>
import { ref, computed, onMounted, onUnmounted, nextTick } from 'vue'
import pinyin from 'pinyin'
import HanziWriter from 'hanzi-writer'
import jsPDF from 'jspdf'
import html2canvas from 'html2canvas'

// 辅助格线类型选项
const gridTypes = ['无', '方格', '田字格', '米字格', '椭圆米字格', '回宫格']

// 组件类型定义
const componentTypes = {
  SINGLE_CHAR: '单字组件',
  TRACE_CHAR: '描红组件',
  EMOJI_CHAR: 'emoji组件'
}

// 组件库
const componentLibrary = ref([
  {
    id: 'single-char',
    name: '单字组件',
    type: componentTypes.SINGLE_CHAR,
    description: '单个文字组件，支持各种辅助格线',
    icon: '田',
    defaultProps: {
      text: '字',
      font: '楷体',
      size: 70,
      color: '#FF0000',
      opacity: 50,
      gridType: '田字格',
      showPinyinGrid: false,
      autoFillPinyin: false
    }
  },
  {
    id: 'trace-char',
    name: '描红组件',
    type: componentTypes.TRACE_CHAR,
    description: '描红练习组件，包含多个并排排列的文字，支持笔画顺序显示',
    icon: '描',
    defaultProps: {
      text: '字',
      font: '楷体',
      size: 70,
      color: '#FF0000',
      opacity: 50,
      gridType: '田字格',
      showPinyinGrid: true,
      autoFillPinyin: true,
      showStrokeOrder: true,
      charCount: 4,
      traceCount: 4,
      gridCount: 6 // 框格总数，默认为6个
    }
  },
  {
    id: 'emoji-char',
    name: 'emoji组件',
    type: componentTypes.EMOJI_CHAR,
    description: 'emoji表情组件，支持自由缩放和编辑',
    icon: '😊',
    defaultProps: {
      text: '😊',
      size: 100,
      color: '#000000',
      opacity: 100,
      gridType: '无',
      showPinyinGrid: false,
      autoFillPinyin: false
    }
  }
  // 这里可以添加更多组件
])

// 字帖元素数据
const characters = ref([
  { id: '1', chars: [{ id: '11', text: '亲', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 100, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '2', chars: [{ id: '21', text: '育', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 200, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '3', chars: [{ id: '31', text: '书', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 300, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '4', chars: [{ id: '41', text: '帖', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 400, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '5', chars: [{ id: '51', text: '，', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 480, y: 100, gridType: '无', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '6', chars: [{ id: '61', text: '助', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 530, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '7', chars: [{ id: '71', text: '力', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 630, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '8', chars: [{ id: '81', text: '快', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 730, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '9', chars: [{ id: '91', text: '乐', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 830, y: 100, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '10', chars: [{ id: '101', text: '家', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 100, y: 220, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '11', chars: [{ id: '111', text: '庭', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 200, y: 220, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '12', chars: [{ id: '121', text: '教', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 300, y: 220, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] },
  { id: '13', chars: [{ id: '131', text: '育', font: '楷体', size: 60, color: '#FF0000', opacity: 50, x: 400, y: 220, gridType: '田字格', showPinyinGrid: false, autoFillPinyin: false, componentType: componentTypes.SINGLE_CHAR }] }
])

// 选中的元素
const selectedElement = ref(null)

// 字体选项
const fontOptions = ['楷体', '宋体', '黑体', '微软雅黑', 'Arial']

// emoji选项（分类）
const emojiCategories = [
  {
    name: '表情',
    emojis: ['😊', '😂', '😍', '🤔', '😢', '😎', '🤣', '😭', '😡', '🤗', '😴', '🤩', '🤯', '😷', '😳', '😵', '🤠', '😇', '🙃', '😌']
  },
  {
    name: '手势',
    emojis: ['👍', '👎', '👌', '✌️', '🤝', '🤞', '✋', '🤟', '🤘', '🤙', '👏', '🙌', '💪', '👊', '✊', '🤛', '🤜', '🤲', '🙏', '🤝']
  },
  {
    name: '物品',
    emojis: ['🎁', '🎈', '🎉', '🎊', '🎯', '🎨', '🎭', '🎪', '🎬', '🎤', '🎧', '🎼', '🎹', '🎻', '🎵', '🎶', '🎸', '🎺', '🎷', '🎹']
  },
  {
    name: '动物',
    emojis: ['🐶', '🐱', '🐭', '🐹', '🐰', '🦊', '🐻', '🐼', '🐨', '🐯', '🦁', '🐮', '🐷', '🐸', '🐵', '🐔', '🐧', '🐦', '🐤', '🐣']
  },
  {
    name: '食物',
    emojis: ['🍎', '🍊', '🍋', '🍌', '🍉', '🍇', '🍓', '🍈', '🍒', '🍑', '🍍', '🥥', '🥝', '🍅', '🥑', '🥦', '🥬', '🥒', '🌽', '🥕']
  }
]

// 当前选中的表情分类
const selectedEmojiCategory = ref(0)

// 拖拽状态
const dragState = ref({
  isDragging: false,
  currentElement: null,
  startX: 0,
  startY: 0,
  offsetX: 0,
  offsetY: 0,
  elementStartPositions: new Map()
})

// 框选状态
const selectMode = ref(false)
const selectionBox = ref({
  startX: 0,
  startY: 0,
  width: 0,
  height: 0,
  isActive: false
})
const selectedElements = ref([])

// 组件拖拽状态
const componentDragState = ref({
  isDragging: false,
  componentId: null
})

// 批量输入文本
const batchInputText = ref('')

// 复制的元素
const copiedElements = ref([])

// 右键菜单状态
const contextMenu = ref({
  visible: false,
  x: 0,
  y: 0
})

// 批量修改状态
const batchEditState = ref({
  // 批量修改前的元素状态（用于撤销）
  preEditState: [],
  // 批量修改的属性值
  properties: {
    font: null,
    size: null,
    color: null,
    opacity: null,
    autoFillPinyin: null,
    showPinyinGrid: null,
    gridType: null
  },
  // 选中元素是否都是描红组件
  allTraceChars: false
})

// 当前选中的tab
const activeTab = ref('properties')

// PDF导出弹窗状态
const pdfExportDialog = ref({
  visible: false,
  thumbnail: '',
  filename: '亲育书帖',
  quality: 60,
  scale: 3,
  compress: true,
  tempContainer: null
})

// 保存模板弹窗状态
const saveTemplateDialog = ref({
  visible: false,
  thumbnail: '',
  filename: '模板',
  description: '',
  tempContainer: null
})

// 模板列表
const templates = ref([])

// 当前活动页面
const activePage = ref('design') // 'design' 或 'my-space'

// 提示框状态
const notification = ref({
  visible: false,
  message: '',
  type: 'success' // success, error, info
})

// 确认对话框状态
const confirmDialog = ref({
  visible: false,
  title: '',
  message: '',
  confirmText: '确定',
  cancelText: '取消',
  onConfirm: null,
  onCancel: null
})

// 用户信息
const userInfo = ref({
  account: '',
  province: '',
  city: '',
  school: '',
  grade: ''
})

// 编辑状态
const isEditingInfo = ref(false)

// 当前选中的菜单选项
const selectedMenuOption = ref('info') // info, templates, published, collections

// 资料站相关状态
const resourceStationTemplates = ref([]) // 资料站模板列表
const isPublishing = ref(false) // 发布状态
const userPublishedTemplates = ref([]) // 用户已发布的模板
const userCollections = ref([]) // 用户收藏的模板

// 标签选项
const gradeOptions = ['幼儿园', '一年级', '二年级', '三年级', '四年级', '五年级', '六年级', '初一', '初二', '初三', '高一', '高二', '高三']
const subjectOptions = ['语文', '数学', '外语', '美术']
const typeOptions = ['字帖', '笔记', '练习', '试题']
const provinceOptions = ['北京市', '上海市', '广东省', '江苏省', '浙江省', '四川省', '湖北省', '湖南省', '山东省', '河南省', '河北省', '辽宁省', '吉林省', '黑龙江省', '安徽省', '福建省', '江西省', '广西壮族自治区', '海南省', '重庆市', '贵州省', '云南省', '西藏自治区', '陕西省', '甘肃省', '青海省', '宁夏回族自治区', '新疆维吾尔自治区', '内蒙古自治区', '山西省', '天津市']

// 城市选项（示例，实际应用中可能需要更完整的城市数据）
const cityOptions = {
  '北京市': ['北京市'],
  '上海市': ['上海市'],
  '广东省': ['广州市', '深圳市', '东莞市', '佛山市', '珠海市', '中山市', '汕头市', '惠州市', '湛江市', '江门市', '肇庆市', '茂名市', '揭阳市', '清远市', '韶关市', '阳江市', '梅州市', '潮州市', '河源市', '汕尾市', '云浮市'],
  '江苏省': ['南京市', '苏州市', '无锡市', '常州市', '南通市', '徐州市', '连云港市', '淮安市', '盐城市', '扬州市', '镇江市', '泰州市', '宿迁市'],
  '浙江省': ['杭州市', '宁波市', '温州市', '嘉兴市', '湖州市', '绍兴市', '金华市', '衢州市', '舟山市', '台州市', '丽水市']
}

// 筛选条件
const filterOptions = ref({
  grade: '',
  subject: '',
  province: '',
  city: '',
  type: '',
  year: ''
})

// 搜索关键词
const searchKeyword = ref('')

// 发布模板表单
const publishForm = ref({
  grade: '',
  subject: '',
  province: '',
  city: '',
  school: '',
  type: ''
})

// 发布模板弹窗状态
const publishDialog = ref({
  visible: false,
  templateId: null
})

// 操作历史记录
const history = ref([])
const historyIndex = ref(-1)

// 最大历史记录数量
const MAX_HISTORY = 50

// 鼠标位置
const mousePosition = ref({
  x: 0,
  y: 0
})

// 画布引用
const canvas = ref(null)



// 画布设置
const canvasSize = ref({
  width: 2480, // A4纸宽度（像素）
  height: 3508 // A4纸高度（像素）
})

// 画布方向
const canvasOrientation = ref('portrait') // portrait 或 landscape

// 当前页码
const currentPage = ref(1)

// 页脚文本栏设置
const footerLeftText = ref('亲育书帖助力快乐家庭教育')
const footerRightText = ref('北京盈祥盛财科技有限公司')

// Logo栏设置
const logoSettings = ref({
  text: '幼升小资料站',
  fontSize: 60
})

// 页边距设置（单位：mm）
const pageMargins = ref({
  // 竖版
  portrait: {
    top: 14.0625, // 再减少25%
    bottom: 14.0625, // 再减少25%
    left: 20,
    right: 20
  },
  // 横版
  landscape: {
    top: 11.25, // 再减少25%
    bottom: 11.25, // 再减少25%
    left: 25,
    right: 25
  }
})

// 页眉页脚设置（单位：mm）
const headerFooterSettings = ref({
  // 竖版
  portrait: {
    header: {
      height: 15,
      margin: 5 // 页眉距内容区
    },
    footer: {
      height: 15,
      margin: 5 // 页脚距内容区
    }
  },
  // 横版
  landscape: {
    header: {
      height: 12,
      margin: 4 // 页眉距内容区
    },
    footer: {
      height: 12,
      margin: 4 // 页脚距内容区
    }
  }
})

// 内容区大小（单位：mm）
const contentAreaSize = ref({
  portrait: {
    width: 170,
    height: 247
  },
  landscape: {
    width: 247,
    height: 170
  }
})

// 像素转换因子（1mm = 12像素）
const MM_TO_PIXEL = 12

// 计算实际内容区的像素位置和大小
const contentArea = computed(() => {
  const orientation = canvasOrientation.value
  const margins = pageMargins.value[orientation]
  const headerFooter = headerFooterSettings.value[orientation]
  
  // 计算像素值
  const topMargin = margins.top * MM_TO_PIXEL
  const bottomMargin = margins.bottom * MM_TO_PIXEL
  const leftMargin = margins.left * MM_TO_PIXEL
  const rightMargin = margins.right * MM_TO_PIXEL
  
  const headerHeight = headerFooter.header.height * MM_TO_PIXEL
  const headerMargin = headerFooter.header.margin * MM_TO_PIXEL
  const footerHeight = headerFooter.footer.height * MM_TO_PIXEL
  const footerMargin = headerFooter.footer.margin * MM_TO_PIXEL
  
  // 计算内容区位置和大小
  const contentTop = topMargin + headerHeight + headerMargin
  const contentLeft = leftMargin
  const contentWidth = canvasSize.value.width - leftMargin - rightMargin
  const contentHeight = canvasSize.value.height - topMargin - bottomMargin - headerHeight - headerMargin - footerHeight - footerMargin
  
  return {
    top: contentTop,
    left: contentLeft,
    width: contentWidth,
    height: contentHeight
  }
})

// 当前选中的画布尺寸索引
const selectedCanvasSizeIndex = ref(0) // 默认选中A4

// 画布缩放比例
const canvasScale = ref(0.35) // 默认缩放比例

// 画布位置偏移
const canvasOffset = ref({ x: 0, y: 0 })

// 画布拖拽状态
const canvasDragState = ref({
  isDragging: false,
  startX: 0,
  startY: 0,
  startOffsetX: 0,
  startOffsetY: 0
})

// 页面布局网格配置
const layoutGridConfig = ref({
  enabled: true,
  snapEnabled: false,
  type: 'line',
  gridSize: 20,
  offsetX: 0,
  offsetY: 0,
  snapThreshold: 10,
  snapMode: 'edge',
  snapToEdge: true,
  snapToCenter: false,
  gridColor: 'rgba(200, 200, 200, 0.4)',
  gridLineWidth: 1,
  showGuideLines: true,
  guideLineColor: '#1890ff',
  showDistanceLabel: true,
  showVerticalCenterLine: true,
  showHorizontalCenterLine: true
})

// 辅助参考线状态
const guideLinesState = ref({
  // 是否显示参考线
  visible: false,
  // 水平参考线（对齐其他元素的y坐标）
  horizontal: [],
  // 垂直参考线（对齐其他元素的x坐标）
  vertical: [],
  // 距离标注
  distanceLabels: []
})

// 画布样式
const canvasStyle = computed(() => {
  return {
    position: 'absolute',
    left: '0',
    top: '0',
    width: `${canvasSize.value.width}px`,
    height: `${canvasSize.value.height}px`,
    backgroundColor: 'white',
    boxShadow: '0 0 10px rgba(0,0,0,0.1)',
    transform: `translate(${canvasOffset.value.x}px, ${canvasOffset.value.y}px) scale(${canvasScale.value})`,
    transformOrigin: 'top left',
    transition: 'transform 0.3s ease',
    overflow: 'hidden'
  }
})

// 页眉样式
const headerStyle = computed(() => {
  const orientation = canvasOrientation.value
  const margins = pageMargins.value[orientation]
  const headerFooter = headerFooterSettings.value[orientation]
  
  const top = margins.top * MM_TO_PIXEL
  const left = margins.left * MM_TO_PIXEL
  const width = canvasSize.value.width - margins.left * MM_TO_PIXEL - margins.right * MM_TO_PIXEL
  const height = headerFooter.header.height * MM_TO_PIXEL
  
  return {
    position: 'absolute',
    top: `${top}px`,
    left: `${left}px`,
    width: `${width}px`,
    height: `${height}px`,
    borderBottom: '1px solid green',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    fontSize: '12pt',
    fontFamily: 'Arial, sans-serif',
    userSelect: 'none'
  }
})

// Logo栏样式
const logoStyle = computed(() => {
  const orientation = canvasOrientation.value
  const margins = pageMargins.value[orientation]
  const headerFooter = headerFooterSettings.value[orientation]
  
  const top = margins.top * MM_TO_PIXEL
  const left = margins.left * MM_TO_PIXEL
  const height = headerFooter.header.height * MM_TO_PIXEL
  
  return {
    position: 'absolute',
    top: `${top}px`,
    left: `${left}px`,
    height: `${height}px`,
    display: 'flex',
    alignItems: 'center',
    paddingLeft: '10px',
    fontSize: `${logoSettings.value.fontSize}px`,
    fontFamily: 'Arial, sans-serif',
    color: '#006400', // 与辅助框线相同的颜色
    fontWeight: 'bold',
    lineHeight: `${height}px`,
    userSelect: 'none'
  }
})

// Logo字体大小上限（100%页眉高度）
const maxLogoFontSize = computed(() => {
  const orientation = canvasOrientation.value
  const headerFooter = headerFooterSettings.value[orientation]
  const height = headerFooter.header.height * MM_TO_PIXEL
  return Math.floor(height)
})

// 页脚样式
const footerStyle = computed(() => {
  const orientation = canvasOrientation.value
  const margins = pageMargins.value[orientation]
  const headerFooter = headerFooterSettings.value[orientation]
  
  const bottom = margins.bottom * MM_TO_PIXEL
  const left = margins.left * MM_TO_PIXEL
  const width = canvasSize.value.width - margins.left * MM_TO_PIXEL - margins.right * MM_TO_PIXEL
  const height = headerFooter.footer.height * MM_TO_PIXEL
  
  const top = canvasSize.value.height - bottom - height
  
  return {
    position: 'absolute',
    top: `${top}px`,
    left: `${left}px`,
    width: `${width}px`,
    height: `${height}px`,
    borderTop: '1px solid green',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center',
    fontSize: '30px',
    color: '#006400',
    fontFamily: 'Arial, sans-serif',
    userSelect: 'none'
  }
})

// 姓名栏样式（上方）
const nameFieldStyle = computed(() => {
  const orientation = canvasOrientation.value
  const margins = pageMargins.value[orientation]
  const headerFooter = headerFooterSettings.value[orientation]
  
  const top = margins.top * MM_TO_PIXEL
  const headerHeight = headerFooter.header.height * MM_TO_PIXEL
  const right = margins.right * MM_TO_PIXEL
  const fieldWidth = 700 // 宽度设置为700px
  
  return {
    position: 'absolute',
    top: `${top + headerHeight * 0.1}px`,
    right: `${right + 20}px`,
    width: `${fieldWidth}px`,
    height: `${headerHeight * 0.35}px`,
    display: 'flex',
    alignItems: 'center',
    fontSize: '40px',
    fontFamily: 'Arial, sans-serif',
    color: '#006400', // 与辅助框线相同的颜色
    textAlign: 'left',
    userSelect: 'none'
  }
})

// 日期栏样式（下方）
const dateFieldStyle = computed(() => {
  const orientation = canvasOrientation.value
  const margins = pageMargins.value[orientation]
  const headerFooter = headerFooterSettings.value[orientation]
  
  const top = margins.top * MM_TO_PIXEL
  const headerHeight = headerFooter.header.height * MM_TO_PIXEL
  const right = margins.right * MM_TO_PIXEL
  const fieldWidth = 700 // 宽度设置为700px
  
  return {
    position: 'absolute',
    top: `${top + headerHeight * 0.55}px`,
    right: `${right + 20}px`,
    width: `${fieldWidth}px`,
    height: `${headerHeight * 0.35}px`,
    display: 'flex',
    alignItems: 'center',
    fontSize: '40px',
    fontFamily: 'Arial, sans-serif',
    color: '#006400', // 与辅助框线相同的颜色
    textAlign: 'left',
    userSelect: 'none'
  }
})

// 页脚左文本栏样式
const footerLeftTextStyle = computed(() => {
  return {
    position: 'absolute',
    left: '20px',
    top: '50%',
    transform: 'translateY(-50%)',
    fontSize: '30px',
    color: '#006400',
    fontFamily: 'Arial, sans-serif',
    textAlign: 'left',
    userSelect: 'none'
  }
})

// 页脚右文本栏样式
const footerRightTextStyle = computed(() => {
  return {
    position: 'absolute',
    right: '20px',
    top: '50%',
    transform: 'translateY(-50%)',
    fontSize: '30px',
    color: '#006400',
    fontFamily: 'Arial, sans-serif',
    textAlign: 'right',
    userSelect: 'none'
  }
})

// 内容区样式
const contentAreaStyle = computed(() => {
  const area = contentArea.value
  
  return {
    position: 'absolute',
    top: `${area.top}px`,
    left: `${area.left}px`,
    width: `${area.width}px`,
    height: `${area.height}px`,
    border: '1px dashed blue',
    pointerEvents: 'none'
  }
})

// 画布尺寸选项
const canvasSizeOptions = [
  { name: 'A4', width: 2480, height: 3508 }
]

// 更改画布尺寸
const changeCanvasSize = (size) => {
  let width = size.width
  let height = size.height
  
  // 根据画布方向调整宽高
  if (canvasOrientation.value === 'landscape' && width < height) {
    // 横排模式，交换宽高
    [width, height] = [height, width]
  }
  
  canvasSize.value = { width, height }
  
  // 计算初始缩放比例，使画布宽度刚好铺满编辑区
  if (canvas.value) {
    // 使用clientWidth获取从编辑区最左侧到右侧滚动条的宽度
    const editAreaWidth = canvas.value.clientWidth
    const initialScale = editAreaWidth / width
    canvasScale.value = Math.max(0.1, Math.min(2, initialScale))
    // 重置画布偏移
    canvasOffset.value = { x: 0, y: 0 }
  }
}

// 更改画布方向
const changeCanvasOrientation = () => {
  // 重新应用当前选中的画布尺寸，以根据新方向调整宽高
  if (selectedCanvasSizeIndex.value >= 0 && selectedCanvasSizeIndex.value < canvasSizeOptions.length) {
    changeCanvasSize(canvasSizeOptions[selectedCanvasSizeIndex.value])
  }
}

// 缩放画布
const zoomCanvas = (delta) => {
  const newScale = canvasScale.value + delta
  if (newScale >= 0.2 && newScale <= 2) {
    canvasScale.value = newScale
  }
}

// 恢复网格默认配置
const resetLayoutGridConfig = () => {
  layoutGridConfig.value = {
    enabled: false,
    snapEnabled: false,
    type: 'line',
    gridSize: 20,
    offsetX: 0,
    offsetY: 0,
    snapThreshold: 10,
    snapMode: 'edge',
    snapToEdge: true,
    snapToCenter: false,
    gridColor: 'rgba(200, 200, 200, 0.4)',
    gridLineWidth: 1,
    showGuideLines: true,
    guideLineColor: '#1890ff',
    showDistanceLabel: true,
    showVerticalCenterLine: true,
    showHorizontalCenterLine: true
  }
}

// 处理鼠标滚轮事件（用于缩放）
const handleWheel = (event) => {
  event.preventDefault()
  const delta = event.deltaY > 0 ? -0.1 : 0.1
  
  // 计算鼠标在画布上的位置
  if (canvas.value) {
    const rect = canvas.value.getBoundingClientRect()
    const mouseX = event.clientX - rect.left
    const mouseY = event.clientY - rect.top
    
    // 计算鼠标相对于画布左上角的偏移
    const offsetX = mouseX
    const offsetY = mouseY
    
    // 计算缩放前的偏移
    const preScaleOffsetX = canvasOffset.value.x
    const preScaleOffsetY = canvasOffset.value.y
    
    // 执行缩放
    const preScale = canvasScale.value
    zoomCanvas(delta)
    const postScale = canvasScale.value
    
    // 调整偏移量，使缩放中心保持在鼠标位置
    if (postScale !== preScale) {
      const scaleRatio = postScale / preScale
      canvasOffset.value.x = offsetX * (1 - scaleRatio) + preScaleOffsetX * scaleRatio
      canvasOffset.value.y = offsetY * (1 - scaleRatio) + preScaleOffsetY * scaleRatio
    }
  }
}

// 处理画布拖拽开始
const handleCanvasDragStart = (event) => {
  // 只有在没有选中元素且不是框选模式时才允许拖拽画布
  if (!selectedElement.value && selectedElements.value.length === 0 && !selectMode.value) {
    canvasDragState.value = {
      isDragging: true,
      startX: event.clientX,
      startY: event.clientY,
      startOffsetX: canvasOffset.value.x,
      startOffsetY: canvasOffset.value.y
    }
  } else {
    // 否则调用原来的画布点击处理函数
    handleCanvasClick(event)
  }
}

// 处理画布拖拽移动
const handleCanvasDragMove = (event) => {
  if (canvasDragState.value.isDragging) {
    const deltaX = event.clientX - canvasDragState.value.startX
    const deltaY = event.clientY - canvasDragState.value.startY
    
    canvasOffset.value.x = canvasDragState.value.startOffsetX + deltaX
    canvasOffset.value.y = canvasDragState.value.startOffsetY + deltaY
  }
}

// 处理画布拖拽结束
const handleCanvasDragEnd = () => {
  canvasDragState.value.isDragging = false
}

// 将屏幕坐标转换为画布坐标
const screenToCanvas = (screenX, screenY) => {
  if (!canvas.value) return { x: 0, y: 0 }
  
  // 直接使用传入的screenX和screenY作为相对坐标（相对于容器左上角）
  const relativeX = screenX
  const relativeY = screenY
  
  // 转换为画布坐标：先考虑画布偏移，再进行缩放
  const canvasX = (relativeX - canvasOffset.value.x) / canvasScale.value
  const canvasY = (relativeY - canvasOffset.value.y) / canvasScale.value
  
  return { x: canvasX, y: canvasY }
}

// 将画布坐标转换为屏幕坐标
const canvasToScreen = (canvasX, canvasY) => {
  if (!canvas.value) return { x: 0, y: 0 }
  
  const rect = canvas.value.getBoundingClientRect()
  
  // 转换为屏幕坐标：与 canvasToScreenX/Y 函数逻辑一致
  const relativeX = canvasX * canvasScale.value + canvasOffset.value.x
  const relativeY = canvasY * canvasScale.value + canvasOffset.value.y
  
  return { x: relativeX + rect.left, y: relativeY + rect.top }
}

// 节流函数
const throttle = (func, limit) => {
  let inThrottle
  return function() {
    const args = arguments
    const context = this
    if (!inThrottle) {
      func.apply(context, args)
      inThrottle = true
      setTimeout(() => inThrottle = false, limit)
    }
  }
}

// 批量属性检测函数（带性能优化）
const detectBatchProperties = throttle(() => {
  if (selectedElements.value.length === 0) {
    batchEditState.value.allTraceChars = false
    batchEditState.value.properties = {
      font: null,
      size: null,
      color: null,
      opacity: null,
      autoFillPinyin: null,
      showPinyinGrid: null,
      gridType: null,
      showStrokeOrder: null,
      traceCount: null,
      gridCount: null
    }
    return
  }
  
  // 检查是否所有选中元素都属于描红组件
  // 注意：描红组件的第一个字符是 TRACE_CHAR，后续字符是 SINGLE_CHAR
  const allTraceChars = selectedElements.value.every(el => {
    const elementGroup = characters.value.find(group =>
      group.chars.some(char => char.id === el.id)
    )
    return elementGroup && elementGroup.chars.some(char => char.componentType === componentTypes.TRACE_CHAR)
  })
  batchEditState.value.allTraceChars = allTraceChars
  
  // 检测各属性的一致性
  const properties = {
    font: detectCommonProperty('font'),
    size: detectCommonProperty('size'),
    color: detectCommonProperty('color'),
    opacity: detectCommonProperty('opacity'),
    autoFillPinyin: detectCommonProperty('autoFillPinyin'),
    showPinyinGrid: detectCommonProperty('showPinyinGrid'),
    gridType: detectCommonProperty('gridType'),
    showStrokeOrder: allTraceChars ? detectCommonProperty('showStrokeOrder') : null,
    traceCount: allTraceChars ? detectCommonProperty('traceCount') : null,
    gridCount: allTraceChars ? detectCommonProperty('gridCount') : null
  }
  
  batchEditState.value.properties = properties
}, 100) // 100ms 节流

// 检测属性是否一致
const detectCommonProperty = (property) => {
  if (selectedElements.value.length === 0) return null
  
  // 用于跟踪已经处理过的描红组件，避免重复处理
  const processedTraceCharGroups = new Set()
  
  const values = selectedElements.value.map(el => {
    // 找到该元素所在的元素组
    const elementGroup = characters.value.find(group =>
      group.chars.some(char => char.id === el.id)
    )
    
    // 检查该元素是否属于描红组件
    const isTraceCharGroup = elementGroup && elementGroup.chars.some(char => char.componentType === componentTypes.TRACE_CHAR)
    
    // 对于描红组件的特殊处理
    if (isTraceCharGroup && elementGroup) {
      const groupId = elementGroup.id
      
      // 对于只在第一个字符上设置的属性，只处理一次
      const firstCharOnlyProperties = ['autoFillPinyin', 'showPinyinGrid', 'showStrokeOrder', 'traceCount', 'gridCount']
      if (firstCharOnlyProperties.includes(property)) {
        // 如果已经处理过这个组件，跳过
        if (processedTraceCharGroups.has(groupId)) {
          return null // 返回 null 表示跳过这个值
        }
        processedTraceCharGroups.add(groupId)
        // 返回第一个字符的属性值
        const firstChar = elementGroup.chars[0]
        return firstChar?.[property]
      }
      
      // 对于颜色属性，需要特殊处理
      // 因为描红组件的第一个字符是示例字（黑色），后续字符才是描红字
      if (property === 'color') {
        if (elementGroup.chars.length > 1) {
          // 返回第二个字符的颜色（第一个描红字的颜色）
          return elementGroup.chars[1]?.color || el.color
        }
      }
      
      // 对于透明度属性，需要特殊处理
      // 因为描红组件的第一个字符是示例字（100%透明度），后续字符才是描红字
      // 透明度存储在 traceOpacity 中
      if (property === 'opacity') {
        const firstChar = elementGroup.chars[0]
        // 返回 traceOpacity（描红字的透明度设置）
        return firstChar?.traceOpacity || firstChar?.opacity || 70
      }
    }
    
    return el[property]
  }).filter(value => value !== null) // 过滤掉跳过的值
  
  const uniqueValues = [...new Set(values)]
  
  return uniqueValues.length === 1 ? uniqueValues[0] : null
}

// 批量更新属性函数（带性能优化）
const updateBatchProperty = throttle((property, value) => {
  if (selectedElements.value.length === 0) return
  
  // 记录修改前的状态（用于撤销）
  saveBatchEditState()
  
  // 保存当前的选中状态
  const currentSelectedElement = selectedElement.value
  const currentSelectedElements = [...selectedElements.value]
  
  // 跟踪已经处理过的描红组件，避免重复更新
  const processedTraceCharGroups = new Set()
  
  // 批量更新属性
  // 批量修改元素属性
  selectedElements.value.forEach(element => {
    // 检查属性是否适用于该元素
    if (isPropertyApplicable(element, property)) {
      // 找到包含该元素的元素组
      const elementGroup = characters.value.find(group => 
        group.chars.some(char => char.id === element.id)
      )
      
      if (!elementGroup) return
      
      // 检查该元素是否属于描红组件
      const isTraceCharGroup = elementGroup.chars.some(char => char.componentType === componentTypes.TRACE_CHAR)
      
      // 对于描红组件，使用特殊的更新函数
      if (isTraceCharGroup) {
        // 使用元素组的ID来避免重复处理同一个描红组件
        const groupId = elementGroup.id
        if (!processedTraceCharGroups.has(groupId)) {
          processedTraceCharGroups.add(groupId)
          updateTraceCharProperty(elementGroup, property, value)
        }
      } else {
        // 对于单字组件，找到元素组并更新
        const charIndex = elementGroup.chars.findIndex(char => char.id === element.id)
        if (charIndex !== -1) {
          updateSingleCharProperty(elementGroup, charIndex, property, value)
        }
      }
    }
  })
  
  // 强制触发渲染
  characters.value = [...characters.value]
  
  // 恢复之前的选中状态
  selectedElement.value = currentSelectedElement
  selectedElements.value = currentSelectedElements
  
  // 更新批量修改状态
  batchEditState.value.properties[property] = value
  
  // 记录历史
  recordHistory()
}, 50) // 50ms 节流，约20fps

// 检查属性是否适用于元素
const isPropertyApplicable = (element, property) => {
  // 所有元素都适用的属性
  if (['font', 'size', 'color', 'opacity', 'autoFillPinyin', 'showPinyinGrid', 'gridType'].includes(property)) {
    return true
  }
  
  // 描红组件特殊属性
  if ((property === 'showStrokeOrder' || property === 'traceCount' || property === 'gridCount') && element.componentType === componentTypes.TRACE_CHAR) {
    return true
  }
  
  return false
}

// 保存批量修改前的状态
const saveBatchEditState = () => {
  batchEditState.value.preEditState = selectedElements.value.map(element => {
    return {
      id: element.id,
      font: element.font,
      size: element.size,
      color: element.color,
      opacity: element.opacity,
      showStrokeOrder: element.showStrokeOrder,
      autoFillPinyin: element.autoFillPinyin,
      showPinyinGrid: element.showPinyinGrid,
      gridType: element.gridType,
      traceCount: element.traceCount,
      gridCount: element.gridCount
    }
  })
}

// 增加数值
const incrementValue = (property) => {
  if (!batchEditState.value.properties[property]) return
  
  let currentValue = batchEditState.value.properties[property]
  let newValue = currentValue
  
  switch (property) {
    case 'size':
      newValue = Math.min(currentValue + 5, 200)
      break
    case 'opacity':
      newValue = Math.min(currentValue + 5, 100)
      break
  }
  
  updateBatchProperty(property, newValue)
}

// 减少数值
const decrementValue = (property) => {
  if (!batchEditState.value.properties[property]) return
  
  let currentValue = batchEditState.value.properties[property]
  let newValue = currentValue
  
  switch (property) {
    case 'size':
      newValue = Math.max(currentValue - 5, 20)
      break
    case 'opacity':
      newValue = Math.max(currentValue - 5, 0)
      break
  }
  
  updateBatchProperty(property, newValue)
}

// 记录操作历史
const recordHistory = () => {
  // 保存当前状态的深拷贝
  const currentState = JSON.parse(JSON.stringify(characters.value))
  
  // 如果当前不是在历史记录的末尾，则删除当前位置之后的历史记录
  if (historyIndex.value < history.value.length - 1) {
    history.value = history.value.slice(0, historyIndex.value + 1)
  }
  
  // 添加当前状态到历史记录
  history.value.push(currentState)
  
  // 限制历史记录数量
  if (history.value.length > MAX_HISTORY) {
    history.value.shift()
  } else {
    historyIndex.value++
  }
}

// 更新描红组件的属性
const updateTraceCharProperty = (elementGroup, property, value) => {
  const firstChar = elementGroup.chars[0]
  if (!firstChar || !firstChar.isFirst) return
  
  switch (property) {
    case 'traceCount':
      // 更新traceCount属性
      firstChar.traceCount = value
      
      // 计算新的总宽度
      const charWidth = firstChar.size * 2.5
      const totalWidth = charWidth * (1 + (firstChar.gridCount || 6))
      
      // 更新第一个字符的totalWidth
      firstChar.totalWidth = totalWidth
      
      // 更新现有元素的属性
      for (let i = 0; i < elementGroup.chars.length; i++) {
        const char = elementGroup.chars[i]
        if (i > 0) {
          char.x = firstChar.x + i * charWidth
          char.y = firstChar.y
          char.color = (i - 1) < value ? '#FF0000' : 'transparent'
          char.opacity = (i - 1) < value ? (firstChar.traceOpacity || 70) : 100
          char.text = (i - 1) < value ? firstChar.text : ''
        }
      }
      
      // 确保元素数量正确
      if (elementGroup.chars.length !== (firstChar.gridCount || 6) + 1) {
        // 清空现有字符，只保留第一个字符
        elementGroup.chars = [firstChar]
        
        // 创建新的描红文字
        for (let i = 0; i < (firstChar.gridCount || 6); i++) {
          const newChar = {
            id: generateUniqueId(),
            ...firstChar,
            x: firstChar.x + (i + 1) * charWidth,
            y: firstChar.y,
            isFirst: false,
            showPinyinGrid: false,
            showStrokeOrder: false,
            color: i < value ? '#FF0000' : 'transparent',
            opacity: i < value ? (firstChar.traceOpacity || 70) : 100,
            text: i < value ? firstChar.text : '',
            pinyin: '',
            componentType: componentTypes.SINGLE_CHAR
          }
          elementGroup.chars.push(newChar)
        }
        
        // 更新选中元素
        selectedElement.value = elementGroup.chars[0]
        selectedElements.value = elementGroup.chars
      }
      
      // 重新初始化笔画顺序
      initStrokeOrder(firstChar)
      break
      
    case 'autoFillPinyin':
    case 'showPinyinGrid':
      // 只更新第一个字符的属性
      firstChar[property] = value
      
      // 处理自动填充拼音
      if (property === 'autoFillPinyin') {
        if (value) {
          fillPinyin(firstChar)
        } else {
          firstChar.pinyin = ''
        }
      }
      
      // 处理显示拼音格
      if (property === 'showPinyinGrid') {
        // 如果启用拼音格且自动填充拼音已启用，填充拼音
        if (value && firstChar.autoFillPinyin) {
          fillPinyin(firstChar)
        }
      }
      
      // 确保其他文字元素的showPinyinGrid属性为false
      for (let i = 1; i < elementGroup.chars.length; i++) {
        elementGroup.chars[i].showPinyinGrid = false
        elementGroup.chars[i].pinyin = ''
      }
      
      // 强制触发响应式更新
      elementGroup.chars = [...elementGroup.chars]
      break
      
    case 'gridType':
      // 更新所有描红文字的gridType属性
      for (let i = 0; i < elementGroup.chars.length; i++) {
        elementGroup.chars[i][property] = value
      }
      break
      
    case 'gridCount':
      // 更新gridCount属性
      firstChar.gridCount = value
      
      // 计算新的总宽度
      const gridCharWidth = firstChar.size * 2.5
      const gridTotalWidth = gridCharWidth * (1 + value)
      
      // 更新第一个字符的totalWidth
      firstChar.totalWidth = gridTotalWidth
      
      // 确保元素数量正确
      if (elementGroup.chars.length !== value + 1) {
        // 清空现有字符，只保留第一个字符
        elementGroup.chars = [firstChar]
        
        // 创建新的描红文字和占位框格
        for (let i = 0; i < value; i++) {
          const newChar = {
            id: generateUniqueId(),
            ...firstChar,
            x: firstChar.x + (i + 1) * gridCharWidth,
            y: firstChar.y,
            isFirst: false,
            showPinyinGrid: false,
            showStrokeOrder: false,
            color: i < firstChar.traceCount ? '#FF0000' : 'transparent',
            opacity: i < firstChar.traceCount ? (firstChar.traceOpacity || 70) : 100,
            text: i < firstChar.traceCount ? firstChar.text : '',
            pinyin: '',
            componentType: componentTypes.SINGLE_CHAR
          }
          elementGroup.chars.push(newChar)
        }
        
        // 更新选中元素
        selectedElement.value = elementGroup.chars[0]
        selectedElements.value = elementGroup.chars
      } else {
        // 更新现有元素的位置和透明度
        for (let i = 0; i < elementGroup.chars.length; i++) {
          const char = elementGroup.chars[i]
          if (i > 0) {
            char.x = firstChar.x + i * gridCharWidth
            char.opacity = (i - 1) < firstChar.traceCount ? (firstChar.traceOpacity || 70) : 100
          }
        }
      }
      
      // 重新初始化笔画顺序
      initStrokeOrder(firstChar)
      break
      
    case 'size':
      // 更新size属性
      firstChar.size = value
      
      // 计算新的总宽度
      const sizeCharWidth = value * 2.5
      const sizeTotalWidth = sizeCharWidth * (1 + (firstChar.gridCount || 6))
      
      // 更新第一个字符的totalWidth
      firstChar.totalWidth = sizeTotalWidth
      
      // 更新现有元素的属性
      for (let i = 0; i < elementGroup.chars.length; i++) {
        const char = elementGroup.chars[i]
        char.size = value
        if (i > 0) {
          char.x = firstChar.x + i * sizeCharWidth
        }
      }
      
      // 重新初始化笔画顺序
      initStrokeOrder(firstChar)
      break
      
    case 'font':
      // 更新font属性
      firstChar.font = value
      
      // 更新现有元素的属性
      for (let i = 0; i < elementGroup.chars.length; i++) {
        elementGroup.chars[i].font = value
      }
      
      // 重新初始化笔画顺序
      initStrokeOrder(firstChar)
      break
      
    case 'color':
      // 示例字始终保持黑色，描红字使用用户设置的颜色
      firstChar.color = value
      
      // 确保第一个字符始终是黑色
      firstChar.color = '#000000'
      
      // 更新现有元素的属性
      for (let i = 0; i < elementGroup.chars.length; i++) {
        const char = elementGroup.chars[i]
        if (i === 0) {
          // 示例字始终保持黑色
          char.color = '#000000'
        } else {
          // 描红文字使用用户设置的颜色
          char.color = i - 1 < firstChar.traceCount ? value : 'transparent'
        }
      }
      
      // 重新初始化笔画顺序
      initStrokeOrder(firstChar)
      break
      
    case 'opacity':
      // 示例字始终保持100%透明度，描红字使用用户设置的透明度
      // 存储用户设置的透明度值，用于描红字
      firstChar.traceOpacity = value
      
      // 确保第一个字符始终是100%透明度
      firstChar.opacity = 100
      
      // 更新现有元素的属性
      for (let i = 0; i < elementGroup.chars.length; i++) {
        const char = elementGroup.chars[i]
        if (i === 0) {
          // 示例字始终保持100%透明度
          char.opacity = 100
        } else {
          // 描红文字使用用户设置的透明度
          char.opacity = i - 1 < firstChar.traceCount ? firstChar.traceOpacity : 100
        }
      }
      
      // 重新初始化笔画顺序
      initStrokeOrder(firstChar)
      break
      
    case 'showStrokeOrder':
      // 更新显示笔画顺序属性
      firstChar.showStrokeOrder = value
      
      // 如果启用笔画顺序，初始化笔画顺序
      if (value) {
        initStrokeOrder(firstChar)
      }
      break
      
    default:
      // 其他属性直接更新到第一个字符
      firstChar[property] = value
  }
}

// 更新单字组件的属性
const updateSingleCharProperty = (elementGroup, charIndex, property, value) => {
  // 检查该元素组是否属于描红组件
  const isTraceCharGroup = elementGroup.chars.some(char => char.componentType === componentTypes.TRACE_CHAR)
  
  // 对于描红组件的后续字符，某些属性只在第一个字符上设置
  if (isTraceCharGroup) {
    const firstCharOnlyProperties = ['autoFillPinyin', 'showPinyinGrid', 'showStrokeOrder']
    if (firstCharOnlyProperties.includes(property) && charIndex > 0) {
      // 描红组件的后续字符不处理这些属性
      return
    }
  }
  
  // 单字组件直接更新属性
  elementGroup.chars[charIndex][property] = value
  
  // 处理自动填充拼音
  if (property === 'autoFillPinyin') {
    if (value) {
      fillPinyin(elementGroup.chars[charIndex])
    } else {
      elementGroup.chars[charIndex].pinyin = ''
    }
  }
  
  // 对于颜色属性，确保所有字符都使用相同的颜色（类似描红组件的描红字颜色处理）
  if (property === 'color') {
    // 更新该元素组中所有字符的颜色
    elementGroup.chars.forEach(char => {
      char.color = value
    })
  }
}

// 更新选中元素的属性
const updateProperty = (property, value) => {
  if (selectedElement.value) {
    // 记录历史
    recordHistory()
    
    // 对于位置属性，限制到千分位
    if (property === 'x' || property === 'y') {
      value = parseFloat(value.toFixed(3))
    }
    
    // 对于描红组件的透明度属性，特殊处理
    if (property === 'opacity' && selectedElement.value.componentType === componentTypes.TRACE_CHAR) {
      // 存储描红字的透明度设置
      selectedElement.value.traceOpacity = value
    } else if (property === 'color' && selectedElement.value.componentType === componentTypes.TRACE_CHAR) {
      // 对于描红组件的颜色属性，我们更新selectedElement的color，但示例字始终是黑色
      selectedElement.value[property] = value
    } else {
      // 直接更新selectedElement中的值，确保输入框显示正确
      selectedElement.value[property] = value
    }
    
    // 找到包含选中字符的元素组
    characters.value.forEach(elementGroup => {
      const charIndex = elementGroup.chars.findIndex(char => char.id === selectedElement.value.id)
      if (charIndex !== -1) {
        // 根据组件类型调用不同的处理函数
        if (selectedElement.value.componentType === componentTypes.TRACE_CHAR) {
          updateTraceCharProperty(elementGroup, property, value)
        } else {
          updateSingleCharProperty(elementGroup, charIndex, property, value)
        }
      }
    })
  }
}

// 从组件库添加组件
const addComponentFromLibrary = (componentId, x, y) => {
  const component = componentLibrary.value.find(comp => comp.id === componentId)
  if (component) {
    // 记录历史
    recordHistory()
    
    // 确保元素被放置在内容区内部
    const area = contentArea.value
    // 如果没有指定位置，使用内容区的默认位置
    if (x === undefined || y === undefined) {
      x = area.left + 50
      y = area.top + 50
    } else {
      // 确保指定的位置在内容区内部
      x = Math.max(area.left, x)
      y = Math.max(area.top, y)
    }
    
    if (component.type === componentTypes.TRACE_CHAR) {
      // 描红组件：创建多个并排排列的文字元素
      const chars = []
      const charWidth = component.defaultProps.size * 2.5
      const totalWidth = charWidth * (1 + (component.defaultProps.gridCount || 6))
      
      // 创建第一个文字（带拼音格和笔顺栏）
      const firstChar = {
        id: generateUniqueId(),
        ...component.defaultProps,
        x: x,
        y: y,
        componentType: component.type,
        isFirst: true,
        totalWidth: totalWidth, // 存储总宽度，用于计算笔顺栏位置
        color: '#000000', // 首个文字元素颜色设置为黑色
        opacity: 100, // 透明度100%
        traceOpacity: component.defaultProps.opacity // 存储描红字的透明度设置
      }
      
      // 如果启用了自动填充拼音，填充拼音
      if (firstChar.autoFillPinyin) {
        fillPinyin(firstChar)
      }
      
      chars.push(firstChar)
      
      // 创建其余的描红文字和占位框格（框格总数不包含首个文字）
      for (let i = 0; i < (component.defaultProps.gridCount || 6); i++) {
        const newChar = {
          id: generateUniqueId(),
          ...component.defaultProps,
          x: x + (i + 1) * charWidth,
          y: y,
          componentType: componentTypes.SINGLE_CHAR, // 后续文字使用单字组件类型
          isFirst: false,
          showPinyinGrid: false, // 后续文字不显示拼音格
          showStrokeOrder: false, // 后续文字不显示笔顺栏
          color: i < component.defaultProps.traceCount ? '#FF0000' : 'transparent', // 超出描红数量的文字元素使用透明色
          opacity: i < component.defaultProps.traceCount ? component.defaultProps.opacity : 100, // 超出描红数量的文字元素使用100%透明度
          text: i < component.defaultProps.traceCount ? component.defaultProps.text : '', // 超出描红数量的文字元素使用空文本
          pinyin: '' // 后续文字不显示拼音
        }
        chars.push(newChar)
      }
      
      const newElement = {
        id: generateUniqueId(),
        chars: chars
      }
      characters.value.push(newElement)
      selectedElement.value = firstChar
      selectedElements.value = chars
      
      // 初始化笔画顺序
      initStrokeOrder(firstChar)
    } else if (component.type === componentTypes.EMOJI_CHAR) {
      // emoji组件：创建单个emoji元素
      const newChar = {
        id: generateUniqueId(),
        ...component.defaultProps,
        x: x,
        y: y,
        componentType: component.type
      }
      
      const newElement = {
        id: generateUniqueId(),
        chars: [newChar]
      }
      characters.value.push(newElement)
      selectedElement.value = newChar
      selectedElements.value = [newChar]
    } else {
      // 单字组件：创建单个文字元素
      const newChar = {
        id: generateUniqueId(),
        ...component.defaultProps,
        x: x,
        y: y,
        componentType: component.type
      }
      
      // 如果启用了自动填充拼音，填充拼音
      if (newChar.autoFillPinyin) {
        fillPinyin(newChar)
      }
      
      const newElement = {
        id: generateUniqueId(),
        chars: [newChar]
      }
      characters.value.push(newElement)
      selectedElement.value = newChar
      selectedElements.value = [newChar]
    }
  }
}

// 处理组件拖拽开始
const handleDragStart = (event, componentId) => {
  componentDragState.value = {
    isDragging: true,
    componentId: componentId
  }
  event.dataTransfer.effectAllowed = 'copy'
  event.dataTransfer.setData('text/plain', componentId)
  
  // 创建临时的辅助格线元素作为拖拽图像
  const dragImage = document.createElement('div')
  dragImage.style.width = '40px'
  dragImage.style.height = '40px'
  dragImage.style.border = '1px solid #006400'
  dragImage.style.position = 'relative'
  dragImage.style.background = 'white'
  
  // 添加十字交叉线
  const horizontalLine = document.createElement('div')
  horizontalLine.style.position = 'absolute'
  horizontalLine.style.top = '50%'
  horizontalLine.style.left = '0'
  horizontalLine.style.width = '100%'
  horizontalLine.style.height = '1px'
  horizontalLine.style.background = '#006400'
  horizontalLine.style.transform = 'translateY(-50%)'
  
  const verticalLine = document.createElement('div')
  verticalLine.style.position = 'absolute'
  verticalLine.style.top = '0'
  verticalLine.style.left = '50%'
  verticalLine.style.width = '1px'
  verticalLine.style.height = '100%'
  verticalLine.style.background = '#006400'
  verticalLine.style.transform = 'translateX(-50%)'
  
  dragImage.appendChild(horizontalLine)
  dragImage.appendChild(verticalLine)
  
  // 添加到文档中
  document.body.appendChild(dragImage)
  
  // 设置为拖拽图像
  event.dataTransfer.setDragImage(dragImage, 20, 20)
  
  // 拖拽结束后移除临时元素
  setTimeout(() => {
    document.body.removeChild(dragImage)
  }, 0)
}

// 处理拖拽经过
const handleDragOver = (event) => {
  event.preventDefault()
  event.dataTransfer.dropEffect = 'copy'
}

// 处理拖拽释放
const handleDrop = (event) => {
  event.preventDefault()
  
  if (componentDragState.value.isDragging && canvas.value) {
    // 计算鼠标在画布容器内的相对坐标
    const rect = canvas.value.getBoundingClientRect()
    const screenX = event.clientX - rect.left
    const screenY = event.clientY - rect.top
    
    // 使用统一的坐标转换函数将屏幕坐标转换为画布坐标
    const canvasCoords = screenToCanvas(screenX, screenY)
    let x = canvasCoords.x
    let y = canvasCoords.y
    
    // 确保元素被放置在画布内
    x = Math.max(0, x)
    y = Math.max(0, y)
    x = Math.min(canvasSize.value.width - 100, x) // 100是元素的估计宽度
    y = Math.min(canvasSize.value.height - 100, y) // 100是元素的估计高度
    
    const componentId = componentDragState.value.componentId
    if (componentId) {
      addComponentFromLibrary(componentId, x, y)
    }
  }
  
  // 重置拖拽状态
  componentDragState.value = {
    isDragging: false,
    componentId: null
  }
}

// 单字组件批量输入处理
const handleSingleCharBatchInput = (text, baseX, baseY, sourceElement) => {
  // 单字组件模式：为每个文字创建独立的字符元素
  const newElement = {
    id: generateUniqueId(),
    chars: []
  }

  for (let i = 0; i < text.length; i++) {
    const charText = text[i]
    const newChar = {
      id: generateUniqueId(),
      text: charText,
      font: sourceElement.font,
      size: sourceElement.size,
      color: sourceElement.color,
      opacity: sourceElement.opacity,
      x: baseX + (i * sourceElement.size * 2.5), // 每个文字向右偏移
          y: baseY, // 保持同一行
      gridType: sourceElement.gridType,
      showPinyinGrid: sourceElement.showPinyinGrid || false,
      autoFillPinyin: sourceElement.autoFillPinyin || false,
      componentType: componentTypes.SINGLE_CHAR
    }

    // 如果启用了自动填充拼音，填充拼音
    if (newChar.autoFillPinyin) {
      fillPinyin(newChar)
    }

    newElement.chars.push(newChar)
  }

  // 添加到characters数组
  characters.value.push(newElement)

  // 选中第一个字符
  if (newElement.chars.length > 0) {
    selectedElement.value = newElement.chars[0]
    selectedElements.value = [newElement.chars[0]]
  }
}

// 描红组件批量输入处理
const handleTraceCharBatchInput = (text, baseX, baseY, sourceElement) => {
  // 描红组件模式：为每个文字创建一个描红组件
  const pinyinGridHeight = sourceElement.size * 2.5 * 0.4 // 拼音格高度为文字辅助框线高度的40%
  const charHeight = sourceElement.size * 2.5 + pinyinGridHeight + 10 // 增加高度以容纳拼音格和笔顺栏
  const verticalSpacing = sourceElement.size * 1.5 * 0.3 // 垂直间距，降低70%，设置为字体大小的1.5倍的30%
  const totalRowHeight = charHeight + verticalSpacing // 每行总高度（包括间距）

  for (let i = 0; i < text.length; i++) {
    const charText = text[i]
    const charWidth = sourceElement.size * 2.5
    const gridCount = sourceElement.gridCount || 6
    const totalWidth = charWidth * (1 + gridCount)

    // 创建描红组件的所有元素
    const chars = []

    // 创建第一个文字（带拼音格和笔顺栏）
    const firstChar = {
      id: generateUniqueId(),
      text: charText,
      font: sourceElement.font,
      size: sourceElement.size,
      color: '#000000', // 首个文字元素颜色设置为黑色
      opacity: 100, // 透明度100%
      traceOpacity: sourceElement.traceOpacity || sourceElement.opacity || 50, // 存储描红字的透明度设置，优先使用traceOpacity
      x: baseX, // 左对齐
      y: baseY + (i * totalRowHeight), // 每个描红组件向下偏移，增加垂直间距
      gridType: sourceElement.gridType,
      showPinyinGrid: sourceElement.showPinyinGrid || false,
      autoFillPinyin: sourceElement.autoFillPinyin || false,
      showStrokeOrder: sourceElement.showStrokeOrder || false,
      traceCount: sourceElement.traceCount || 4,
      gridCount: sourceElement.gridCount || 6,
      componentType: componentTypes.TRACE_CHAR,
      isFirst: true,
      totalWidth: totalWidth // 存储总宽度，用于计算笔顺栏位置
    }

    // 如果启用了自动填充拼音，填充拼音
    if (firstChar.autoFillPinyin) {
      fillPinyin(firstChar)
    }

    chars.push(firstChar)

    // 创建其余的描红文字和占位框格（框格总数不包含首个文字）
    for (let j = 0; j < gridCount; j++) {
      const newChar = {
        id: generateUniqueId(),
        text: j < firstChar.traceCount ? firstChar.text : '',
        font: sourceElement.font,
        size: sourceElement.size,
        color: j < firstChar.traceCount ? '#FF0000' : 'transparent',
        opacity: j < firstChar.traceCount ? firstChar.traceOpacity : 100,
        x: firstChar.x + (j + 1) * charWidth,
        y: firstChar.y,
        gridType: sourceElement.gridType,
        showPinyinGrid: false,
        autoFillPinyin: false,
        showStrokeOrder: false,
        traceCount: sourceElement.traceCount || 4,
        gridCount: sourceElement.gridCount || 6,
        componentType: componentTypes.SINGLE_CHAR,
        isFirst: false,
        pinyin: '',
        totalWidth: totalWidth
      }
      chars.push(newChar)
    }

    // 创建新的元素组
    const newElement = {
      id: generateUniqueId(),
      chars: chars
    }

    // 添加到characters数组
    characters.value.push(newElement)
  }

  // 选中最后创建的描红组件的第一个元素
  if (text.length > 0) {
    const lastElement = characters.value[characters.value.length - 1]
    selectedElement.value = lastElement.chars[0]
    selectedElements.value = lastElement.chars

    // 为所有新创建的描红组件初始化笔画顺序
    nextTick(() => {
      characters.value.forEach(elementGroup => {
        if (elementGroup.chars.length > 0 && elementGroup.chars[0].componentType === componentTypes.TRACE_CHAR) {
          initStrokeOrder(elementGroup.chars[0])
        }
      })
    })
  }
}

// 处理批量输入
const handleBatchInput = () => {
  if (batchInputText.value && selectedElement.value) {
    // 记录历史
    recordHistory()

    const text = batchInputText.value
    const baseX = selectedElement.value.x
    const baseY = selectedElement.value.y

    // 检查是否是描红组件
    const isTraceChar = selectedElement.value.componentType === componentTypes.TRACE_CHAR

    // 找到并移除当前元素组
    const targetIndex = characters.value.findIndex(elementGroup =>
      elementGroup.chars.some(char => char.id === selectedElement.value.id)
    )

    if (targetIndex !== -1) {
      characters.value.splice(targetIndex, 1)
    }

    // 根据组件类型调用对应的处理函数
    if (isTraceChar) {
      handleTraceCharBatchInput(text, baseX, baseY, selectedElement.value)
    } else {
      handleSingleCharBatchInput(text, baseX, baseY, selectedElement.value)
    }

    // 清空批量输入框
    batchInputText.value = ''
  }
}

// 复制选中元素
const copySelectedElements = () => {
  // 检查是否有选中的元素
  if (selectedElements.value.length > 0) {
    // 深拷贝选中的元素，确保每次都是全新的副本
    copiedElements.value = selectedElements.value.map(element => {
      return JSON.parse(JSON.stringify({
        ...element,
        id: null // 稍后生成新的ID
      }))
    })
  } else if (selectedElement.value) {
    // 单选模式下，复制单个选中的元素，确保每次都是全新的副本
    copiedElements.value = [JSON.parse(JSON.stringify({
      ...selectedElement.value,
      id: null // 稍后生成新的ID
    }))]
  }
}

// 生成唯一ID的函数
const generateUniqueId = () => {
  return (Date.now() + Math.floor(Math.random() * 1000000)).toString()
}

// 检查元素是否与其他元素重叠
const checkCollision = (newElement) => {
  const newElementWidth = newElement.size * 2.5
  const newElementHeight = newElement.size * 2.5
  const newElementLeft = newElement.x
  const newElementRight = newElement.x + newElementWidth
  const newElementTop = newElement.y
  const newElementBottom = newElement.y + newElementHeight
  
  for (const elementGroup of characters.value) {
    for (const char of elementGroup.chars) {
      const charWidth = char.size * 2.5
      const charHeight = char.size * 2.5
      const charLeft = char.x
      const charRight = char.x + charWidth
      const charTop = char.y
      const charBottom = char.y + charHeight
      
      // 检查是否重叠
      if (newElementLeft < charRight && newElementRight > charLeft &&
          newElementTop < charBottom && newElementBottom > charTop) {
        return true
      }
    }
  }
  return false
}

// 粘贴元素
const pasteElements = (x, y) => {
  if (copiedElements.value.length > 0) {
    // 记录历史
    recordHistory()
    let baseX = 100
    let baseY = 100
    
    // 如果提供了坐标，转换为画布坐标
    if (x && y && canvas.value) {
      // 使用统一的坐标转换函数将屏幕坐标转换为画布坐标
      const canvasCoords = screenToCanvas(x, y)
      baseX = canvasCoords.x
      baseY = canvasCoords.y
    } else if (mousePosition.value.x && mousePosition.value.y) {
      // 使用当前鼠标位置
      const canvasCoords = screenToCanvas(mousePosition.value.x, mousePosition.value.y)
      baseX = canvasCoords.x
      baseY = canvasCoords.y
    }
    
    // 为每个复制的元素创建独立的元素组
    const newElements = []
    let currentX = baseX
    let currentY = baseY
    
    copiedElements.value.forEach((element, index) => {
      const elementWidth = element.size * 2.5
      const elementHeight = element.size * 2.5
      
      // 调整位置，确保元素在画布范围内
      let adjustedX = currentX
      let adjustedY = currentY
      
      // 检查是否超出画布边界
      if (adjustedX < 0) adjustedX = 10
      if (adjustedY < 0) adjustedY = 10
      if (adjustedX + elementWidth > canvasSize.value.width) {
        adjustedX = canvasSize.value.width - elementWidth - 10
      }
      if (adjustedY + elementHeight > canvasSize.value.height) {
        adjustedY = canvasSize.value.height - elementHeight - 10
      }
      
      // 检查是否与其他元素重叠，如果重叠则调整位置
      let collision = true
      let attempts = 0
      const maxAttempts = 100
      
      while (collision && attempts < maxAttempts) {
        const tempElement = {
          ...element,
          x: adjustedX,
          y: adjustedY,
          size: element.size
        }
        
        if (checkCollision(tempElement)) {
          // 尝试向右下方移动
          adjustedX += elementWidth + 10
          
          // 如果超出右边界，换行到下一行
          if (adjustedX + elementWidth > canvasSize.value.width) {
            adjustedX = 10
            adjustedY += elementHeight + 10
            
            // 如果超出下边界，回到顶部
            if (adjustedY + elementHeight > canvasSize.value.height) {
              adjustedY = 10
            }
          }
        } else {
          collision = false
        }
        
        attempts++
      }
      
      const newElementGroup = {
        id: generateUniqueId(), // 确保ID唯一
        chars: []
      }
      
      const newChar = {
        ...element,
        id: generateUniqueId(), // 确保ID唯一
        x: adjustedX,
        y: adjustedY
      }
      newElementGroup.chars.push(newChar)
      characters.value.push(newElementGroup)
      newElements.push(newChar)
      
      // 更新下一个元素的位置
      currentX = adjustedX + elementWidth + 10
      if (currentX + elementWidth > canvasSize.value.width) {
        currentX = 10
        currentY = adjustedY + elementHeight + 10
      } else {
        currentY = adjustedY
      }
    })
    
    // 只选中第一个粘贴出来的新元素
    if (newElements.length > 0) {
      // 确保只选中当前粘贴的元素，不累积之前的选中元素
      selectedElement.value = newElements[0]
      selectedElements.value = [newElements[0]]
    }
  }
}

// 处理键盘事件
const handleKeyDown = (event) => {
  // 检查是否在输入框中
  const target = event.target;
  const isInput = target.tagName === 'INPUT' || target.tagName === 'TEXTAREA' || target.isContentEditable;
  
  // 复制：Ctrl+C 或 Command+C
  if ((event.ctrlKey || event.metaKey) && event.key === 'c') {
    console.log('Copy shortcut pressed')
    copySelectedElements()
  }
  // 粘贴：Ctrl+V 或 Command+V
  if ((event.ctrlKey || event.metaKey) && event.key === 'v') {
    console.log('Paste shortcut pressed')
    // 计算粘贴位置（当前鼠标位置或默认位置）
    const pasteX = mousePosition.value.x || 100
    const pasteY = mousePosition.value.y || 100
    pasteElements(pasteX, pasteY)
  }
  // 撤销：Ctrl+Z 或 Command+Z（只有在非输入框中才触发）
  if (!isInput && (event.ctrlKey || event.metaKey) && event.key === 'z') {
    console.log('Undo shortcut pressed')
    undo()
  }
  // 删除：Delete 键（只有在非输入框中才触发）
  if (!isInput && (event.key === 'Delete' || event.key === 'Backspace')) {
    console.log('Delete shortcut pressed')
    deleteElement()
  }
}

// 处理鼠标右键
const handleContextMenu = (event) => {
  event.preventDefault()
  
  // 当有选中元素或者有复制的元素时，显示右键菜单
  if (selectedElements.value.length > 0 || selectedElement.value || copiedElements.value.length > 0) {
    contextMenu.value = {
      visible: true,
      x: event.clientX,
      y: event.clientY
    }
  }
}

// 关闭右键菜单
const closeContextMenu = () => {
  contextMenu.value = {
    visible: false,
    x: 0,
    y: 0
  }
}

// 撤销操作
const undo = () => {
  if (historyIndex.value > 0) {
    historyIndex.value--
    characters.value = JSON.parse(JSON.stringify(history.value[historyIndex.value]))
  }
}

// 从右键菜单复制
const copyFromContextMenu = () => {
  copySelectedElements()
  closeContextMenu()
}

// 从右键菜单粘贴
const pasteFromContextMenu = () => {
  console.log('Paste from context menu')
  // 直接传递客户端坐标，pasteElements函数会处理坐标转换
  pasteElements(contextMenu.value.x, contextMenu.value.y)
  closeContextMenu()
}

// 从右键菜单删除
const deleteFromContextMenu = () => {
  deleteElement()
  closeContextMenu()
}



// 删除选中元素
const deleteElement = () => {
  // 记录历史
  recordHistory()
  
  if (selectMode.value && selectedElements.value.length > 0) {
    // 框选模式下，删除所有选中的元素
    selectedElements.value.forEach(element => {
      // 找到包含选中字符的元素组
      const elementIndex = characters.value.findIndex(group => 
        group.chars.some(char => char.id === element.id)
      )
      
      if (elementIndex !== -1) {
        const group = characters.value[elementIndex]
        // 从元素组中删除选中的字符
        group.chars = group.chars.filter(char => char.id !== element.id)
        
        // 如果元素组中没有其他字符，则删除整个元素组
        if (group.chars.length === 0) {
          characters.value.splice(elementIndex, 1)
        }
      }
    })
    
    // 清空选中状态
    selectedElements.value = []
    selectedElement.value = null
  } else if (selectedElement.value) {
    // 单选模式下，删除当前选中的元素
    // 找到包含选中字符的元素组
    const elementIndex = characters.value.findIndex(element => 
      element.chars.some(char => char.id === selectedElement.value.id)
    )
    
    if (elementIndex !== -1) {
      const element = characters.value[elementIndex]
      // 从元素组中删除选中的字符
      element.chars = element.chars.filter(char => char.id !== selectedElement.value.id)
      
      // 如果元素组中没有其他字符，则删除整个元素组
      if (element.chars.length === 0) {
        characters.value.splice(elementIndex, 1)
      }
      
      selectedElement.value = null
    }
  }
}

// 计算容器样式
const getContainerStyle = (element) => {
  const size = element.size * 2.5; // 容器大小为字体大小的2.5倍
  // 在正常模式下，只根据selectedElement.value来判断元素是否被选中
  // 在框选模式下，根据selectedElements.value来判断元素是否被选中
  const isSelected = selectMode.value 
    ? selectedElements.value.some(el => el.id === element.id)
    : selectedElement.value && selectedElement.value.id === element.id;
  return {
    position: 'absolute',
    left: `${element.x}px`,
    top: `${element.y}px`,
    width: `${size}px`,
    height: `${size}px`,
    cursor: element.componentType === componentTypes.TRACE_CHAR ? 'move' : 'move',
    border: isSelected ? '2px solid #4CAF50' : '2px solid transparent',
    userSelect: 'none',
    display: 'flex',
    alignItems: 'center',
    justifyContent: 'center'
  }
}

// 将十六进制颜色转换为RGBA
const hexToRgba = (hex, opacityPercent) => {
  const r = parseInt(hex.slice(1, 3), 16)
  const g = parseInt(hex.slice(3, 5), 16)
  const b = parseInt(hex.slice(5, 7), 16)
  const a = opacityPercent / 100
  return `rgba(${r}, ${g}, ${b}, ${a})`
}

// 计算文字样式
const getCharacterStyle = (element) => {
  const containerHeight = element.size * 2.5; // 容器高度
  const fontSize = containerHeight * 0.8; // 字体高度占框线高度的80%
  // 使用元素的透明度设置
  let opacity = element.opacity !== undefined ? element.opacity : 100;
  return {
    fontFamily: element.font || 'Arial',
    fontSize: `${fontSize}px`,
    lineHeight: `${containerHeight}px`,
    color: hexToRgba(element.color, opacity),
    textAlign: 'center'
  }
}

// 处理元素点击
const handleClick = (element, event) => {
  event.stopPropagation()
  
  // 检查是否是描红组件的元素（包括后续元素）
  const elementGroup = characters.value.find(group => 
    group.chars.some(char => char.id === element.id)
  )
  const isTraceChar = elementGroup && elementGroup.chars.some(char => char.componentType === componentTypes.TRACE_CHAR)
  
  if (isTraceChar) {
    // 描红组件：选择整个组件的所有元素
    if (elementGroup) {
      selectedElement.value = elementGroup.chars[0] // 选中第一个元素作为代表
      selectedElements.value = elementGroup.chars // 选中所有元素
      // 检测批量属性
      detectBatchProperties()
    }
  } else if (selectMode.value && (event.ctrlKey || event.metaKey)) {
    // 框选模式下，按住Ctrl键点击已选中的元素，取消选中
    const index = selectedElements.value.findIndex(el => el.id === element.id)
    if (index !== -1) {
      // 从选中列表中移除元素
      selectedElements.value.splice(index, 1)
      // 更新当前选中元素
      if (selectedElements.value.length > 0) {
        selectedElement.value = selectedElements.value[0]
      } else {
        selectedElement.value = null
      }
    } else {
      // 框选模式下，按住Ctrl键点击未选中的元素，添加到选中列表
      selectedElements.value.push(element)
      selectedElement.value = element
    }
    // 检测批量属性
    detectBatchProperties()
  } else {
    // 正常模式下，只选择当前元素
    selectedElement.value = element
    selectedElements.value = [element]
    // 检测批量属性
    detectBatchProperties()
  }
}

// 选择描红组件
const selectTraceCharComponent = (elementGroup, event) => {
  selectedElement.value = elementGroup.chars[0] // 选中第一个元素作为代表
  selectedElements.value = elementGroup.chars // 选中所有元素
  // 记录历史
  recordHistory()
  
  // 记录所有选中元素的起始位置
  const elementStartPositions = new Map()
  elementGroup.chars.forEach(char => {
    elementStartPositions.set(char.id, { x: char.x, y: char.y })
  })
  
  // 开始拖拽所有选中元素，使用第一个元素作为currentElement
  dragState.value = {
    isDragging: true,
    currentElement: elementGroup.chars[0],
    startX: event.clientX,
    startY: event.clientY,
    offsetX: 0,
    offsetY: 0,
    elementStartPositions
  }
}

// 选择单字组件
const selectSingleCharComponent = (element, event) => {
  selectedElement.value = element
  selectedElements.value = [element]
  // 记录历史
  recordHistory()
  
  // 记录元素起始位置
  const elementStartPositions = new Map()
  elementStartPositions.set(element.id, { x: element.x, y: element.y })
  
  dragState.value = {
    isDragging: true,
    currentElement: element,
    startX: event.clientX,
    startY: event.clientY,
    offsetX: 0,
    offsetY: 0,
    elementStartPositions
  }
}

// 框选描红组件组
const selectTraceCharGroupInBox = (elementGroup, boxLeft, boxRight, boxTop, boxBottom) => {
  let shouldSelectGroup = false
  
  // 对于描红组件组，检查是否有任何元素与选择框相交
  elementGroup.chars.forEach(char => {
    const charWidth = char.size * 2.5
    const charHeight = char.size * 2.5
    
    // 元素的画布坐标
    const charLeft = char.x
    const charTop = char.y
    const charRight = charLeft + charWidth
    const charBottom = charTop + charHeight
    
    // 检查元素是否与选择框相交
    if (charLeft < boxRight && charRight > boxLeft &&
        charTop < boxBottom && charBottom > boxTop) {
      shouldSelectGroup = true
    }
  })
  
  // 如果描红组件组有任何元素与选择框相交，选中整个组
  if (shouldSelectGroup) {
    elementGroup.chars.forEach(char => {
      selectedElements.value.push(char)
    })
  }
}

// 框选单字组件组
const selectSingleCharGroupInBox = (elementGroup, boxLeft, boxRight, boxTop, boxBottom) => {
  // 对于非描红组件组，逐个检查元素
  elementGroup.chars.forEach(char => {
    const charWidth = char.size * 2.5
    const charHeight = char.size * 2.5
    
    // 元素的画布坐标
    const charLeft = char.x
    const charTop = char.y
    const charRight = charLeft + charWidth
    const charBottom = charTop + charHeight
    
    // 检查元素是否与选择框相交
    if (charLeft < boxRight && charRight > boxLeft &&
        charTop < boxBottom && charBottom > boxTop) {
      selectedElements.value.push(char)
    }
  })
}

// 磁吸贴靠阈值
const SNAP_THRESHOLD = 5

// 磁吸状态
const snapState = ref({
  isSnapped: false,
  snapType: '',
  snapElementId: null,
  snapAxis: ''
})

// 处理鼠标按下
const handleMouseDown = (element, event) => {
  event.stopPropagation()
  
  // 检查是否是描红组件的元素（包括后续元素）
  const elementGroup = characters.value.find(group => 
    group.chars.some(char => char.id === element.id)
  )
  const isTraceChar = elementGroup && elementGroup.chars.some(char => char.componentType === componentTypes.TRACE_CHAR)
  
  if (selectMode.value) {
    // 框选模式下，保持当前选中状态并开始拖拽
    // 记录历史
    recordHistory()
    
    // 记录所有选中元素的起始位置
    const elementStartPositions = new Map()
    selectedElements.value.forEach(el => {
      elementStartPositions.set(el.id, { x: el.x, y: el.y })
    })
    
    // 开始拖拽所有选中元素
    dragState.value = {
      isDragging: true,
      currentElement: element,
      startX: event.clientX,
      startY: event.clientY,
      offsetX: 0,
      offsetY: 0,
      elementStartPositions
    }
  } else if (isTraceChar) {
    // 描红组件：选择整个组件的所有元素并开始拖拽
    if (elementGroup) {
      selectTraceCharComponent(elementGroup, event)
    }
  } else {
    // 正常模式下，只选择当前元素
    selectSingleCharComponent(element, event)
  }
}



// 网格吸附计算函数
const calculateGridSnapPosition = (elementX, elementY, elementWidth, elementHeight) => {
  if (!layoutGridConfig.value.snapEnabled) {
    return { x: elementX, y: elementY, snapped: false }
  }

  const config = layoutGridConfig.value
  const { gridSize, offsetX, offsetY, snapThreshold, snapMode, snapToEdge, snapToCenter } = config

  let snapX = elementX
  let snapY = elementY
  let snapped = false
  let minDistance = Infinity

  // 边缘吸附模式
  if (snapMode === 'edge' || snapToEdge) {
    // 左边缘吸附到网格线
    const relativeLeft = elementX - offsetX
    const nearestGridLeft = Math.round(relativeLeft / gridSize) * gridSize + offsetX
    const leftDist = Math.abs(elementX - nearestGridLeft)
    if (leftDist < snapThreshold && leftDist < minDistance) {
      snapX = nearestGridLeft
      minDistance = leftDist
      snapped = true
    }

    // 右边缘吸附
    const elementRight = elementX + elementWidth
    const relativeRight = elementRight - offsetX
    const nearestGridRight = Math.round(relativeRight / gridSize) * gridSize + offsetX
    const rightDist = Math.abs(elementRight - nearestGridRight)
    if (rightDist < snapThreshold && rightDist < minDistance) {
      snapX = nearestGridRight - elementWidth
      minDistance = rightDist
      snapped = true
    }

    // 上边缘吸附
    const relativeTop = elementY - offsetY
    const nearestGridTop = Math.round(relativeTop / gridSize) * gridSize + offsetY
    const topDist = Math.abs(elementY - nearestGridTop)
    if (topDist < snapThreshold && topDist < minDistance) {
      snapY = nearestGridTop
      minDistance = topDist
      snapped = true
    }

    // 下边缘吸附
    const elementBottom = elementY + elementHeight
    const relativeBottom = elementBottom - offsetY
    const nearestGridBottom = Math.round(relativeBottom / gridSize) * gridSize + offsetY
    const bottomDist = Math.abs(elementBottom - nearestGridBottom)
    if (bottomDist < snapThreshold && bottomDist < minDistance) {
      snapY = nearestGridBottom - elementHeight
      minDistance = bottomDist
      snapped = true
    }
  }

  // 中心吸附模式
  if (snapMode === 'center' || snapToCenter) {
    const elementCenterX = elementX + elementWidth / 2
    const elementCenterY = elementY + elementHeight / 2

    const relativeCenterX = elementCenterX - offsetX
    const relativeCenterY = elementCenterY - offsetY

    const nearestGridCenterX = Math.round(relativeCenterX / gridSize) * gridSize + offsetX
    const nearestGridCenterY = Math.round(relativeCenterY / gridSize) * gridSize + offsetY

    const centerDistX = Math.abs(elementCenterX - nearestGridCenterX)
    const centerDistY = Math.abs(elementCenterY - nearestGridCenterY)

    if (centerDistX < snapThreshold && centerDistX < minDistance) {
      snapX = nearestGridCenterX - elementWidth / 2
      minDistance = centerDistX
      snapped = true
    }

    if (centerDistY < snapThreshold && centerDistY < minDistance) {
      snapY = nearestGridCenterY - elementHeight / 2
      snapped = true
    }
  }

  return {
    x: snapped ? snapX : elementX,
    y: snapped ? snapY : elementY,
    snapped
  }
}

// 计算辅助参考线
const calculateGuideLines = (currentElement) => {
  if (!layoutGridConfig.value.showGuideLines || !dragState.value.isDragging) {
    guideLinesState.value.visible = false
    guideLinesState.value.horizontal = []
    guideLinesState.value.vertical = []
    guideLinesState.value.distanceLabels = []
    return
  }

  const elementWidth = currentElement.size * 2.5
  const elementHeight = elementWidth
  
  // 当前元素的四条边和中心线
  const currentBounds = {
    left: currentElement.x,
    right: currentElement.x + elementWidth,
    top: currentElement.y,
    bottom: currentElement.y + elementHeight,
    centerX: currentElement.x + elementWidth / 2,
    centerY: currentElement.y + elementHeight / 2
  }

  const horizontalLines = []
  const verticalLines = []
  const distanceLabels = []
  
  // 对齐阈值
  const alignThreshold = 5

  // 遍历所有其他元素
  characters.value.forEach(group => {
    group.chars.forEach(char => {
      // 跳过当前拖拽的元素和选中的元素
      if (char.id === currentElement.id) return
      if (selectedElements.value.some(el => el.id === char.id)) return

      const charWidth = char.size * 2.5
      const charHeight = charWidth
      
      const charBounds = {
        left: char.x,
        right: char.x + charWidth,
        top: char.y,
        bottom: char.y + charHeight,
        centerX: char.x + charWidth / 2,
        centerY: char.y + charHeight / 2
      }

      // 检查水平对齐（y坐标对齐）
      const yAlignments = [
        { type: 'top', current: currentBounds.top, target: charBounds.top },
        { type: 'center', current: currentBounds.centerY, target: charBounds.centerY },
        { type: 'bottom', current: currentBounds.bottom, target: charBounds.bottom }
      ]

      yAlignments.forEach(align => {
        if (Math.abs(align.current - align.target) < alignThreshold) {
          // 找到水平参考线
          const lineY = align.target
          // 计算参考线的x范围（从两个元素中较左的到较右的）
          const minX = Math.min(currentBounds.left, charBounds.left)
          const maxX = Math.max(currentBounds.right, charBounds.right)
          
          horizontalLines.push({
            y: lineY,
            x1: minX,
            x2: maxX,
            type: align.type
          })

          // 计算水平距离
          let distance = 0
          let distanceX = 0
          let distanceY = 0
          
          if (currentBounds.right <= charBounds.left) {
            distance = charBounds.left - currentBounds.right
            distanceX = currentBounds.right + distance / 2
            distanceY = lineY
          } else if (charBounds.right <= currentBounds.left) {
            distance = currentBounds.left - charBounds.right
            distanceX = charBounds.right + distance / 2
            distanceY = lineY
          }

          if (distance > 0) {
            distanceLabels.push({
              x: distanceX,
              y: distanceY - 10,
              text: `${Math.round(distance)}px`,
              type: 'horizontal'
            })
          }
        }
      })

      // 检查垂直对齐（x坐标对齐）
      const xAlignments = [
        { type: 'left', current: currentBounds.left, target: charBounds.left },
        { type: 'center', current: currentBounds.centerX, target: charBounds.centerX },
        { type: 'right', current: currentBounds.right, target: charBounds.right }
      ]

      xAlignments.forEach(align => {
        if (Math.abs(align.current - align.target) < alignThreshold) {
          // 找到垂直参考线
          const lineX = align.target
          // 计算参考线的y范围
          const minY = Math.min(currentBounds.top, charBounds.top)
          const maxY = Math.max(currentBounds.bottom, charBounds.bottom)
          
          verticalLines.push({
            x: lineX,
            y1: minY,
            y2: maxY,
            type: align.type
          })

          // 计算垂直距离
          let distance = 0
          let distanceX = 0
          let distanceY = 0
          
          if (currentBounds.bottom <= charBounds.top) {
            distance = charBounds.top - currentBounds.bottom
            distanceX = lineX
            distanceY = currentBounds.bottom + distance / 2
          } else if (charBounds.bottom <= currentBounds.top) {
            distance = currentBounds.top - charBounds.bottom
            distanceX = lineX
            distanceY = charBounds.bottom + distance / 2
          }

          if (distance > 0) {
            distanceLabels.push({
              x: distanceX + 5,
              y: distanceY,
              text: `${Math.round(distance)}px`,
              type: 'vertical'
            })
          }
        }
      })
    })
  })

  guideLinesState.value.visible = horizontalLines.length > 0 || verticalLines.length > 0
  guideLinesState.value.horizontal = horizontalLines
  guideLinesState.value.vertical = verticalLines
  guideLinesState.value.distanceLabels = distanceLabels
}

// 处理鼠标移动
const handleMouseMove = (event) => {
  // 更新鼠标位置
  if (canvas.value) {
    const rect = canvas.value.getBoundingClientRect()
    // 计算鼠标在画布上的位置，考虑缩放和偏移
    const screenX = event.clientX - rect.left
    const screenY = event.clientY - rect.top
    mousePosition.value = {
      x: screenX,
      y: screenY
    }
  }

  // 处理画布拖拽
  if (canvasDragState.value.isDragging) {
    handleCanvasDragMove(event)
    return
  }

  // 处理框选模式
  if (selectMode.value && selectionBox.value.isActive) {
    if (canvas.value) {
      const rect = canvas.value.getBoundingClientRect()
      const screenX = event.clientX - rect.left
      const screenY = event.clientY - rect.top
      
      // 将屏幕坐标转换为画布坐标
      const canvasCoords = screenToCanvas(screenX, screenY)
      
      // 更新选择框大小
      selectionBox.value.width = canvasCoords.x - selectionBox.value.startX
      selectionBox.value.height = canvasCoords.y - selectionBox.value.startY
    }
  } else if (dragState.value.isDragging && dragState.value.currentElement) {
    // 计算鼠标相对于起始位置的屏幕像素距离（使用绝对位置计算，避免累积误差）
    const totalDeltaScreenX = event.clientX - dragState.value.startX
    const totalDeltaScreenY = event.clientY - dragState.value.startY
    
    // 将屏幕像素距离转换为画布坐标距离（只考虑缩放，不考虑偏移）
    const canvasDeltaX = totalDeltaScreenX / canvasScale.value
    const canvasDeltaY = totalDeltaScreenY / canvasScale.value
    
    // 直接移动元素，使用绝对位置计算确保元素跟随鼠标
    selectedElements.value.forEach(element => {
      // 获取元素的起始位置
      const startPos = dragState.value.elementStartPositions.get(element.id)
      if (!startPos) return
      
      // 计算新的绝对位置 = 起始位置 + 总偏移量
      let newX = startPos.x + canvasDeltaX
      let newY = startPos.y + canvasDeltaY
      
      // 计算元素尺寸
      const elementWidth = element.size * 2.5
      const elementHeight = element.size * 2.5
      
      // 应用网格吸附
      const snapResult = calculateGridSnapPosition(newX, newY, elementWidth, elementHeight)
      if (snapResult.snapped) {
        newX = snapResult.x
        newY = snapResult.y
      }
      
      // 确保元素不会被拖拽到内容区外部
      const area = contentArea.value
      newX = Math.max(area.left, newX)
      newY = Math.max(area.top, newY)
      newX = Math.min(area.left + area.width - elementWidth, newX)
      newY = Math.min(area.top + area.height - elementHeight, newY)
      
      // 查找元素在characters数组中的实际位置
      characters.value.forEach(elementGroup => {
        const charIndex = elementGroup.chars.findIndex(char => char.id === element.id)
        if (charIndex !== -1) {
          // 直接设置元素的新位置（而非累加）
          elementGroup.chars[charIndex].x = newX
          elementGroup.chars[charIndex].y = newY
        }
      })
      
      // 更新selectedElement中的值，确保属性面板显示正确
      if (selectedElement.value && selectedElement.value.id === element.id) {
        selectedElement.value.x = newX
        selectedElement.value.y = newY
      }
    })
    
    // 计算并显示辅助参考线
    if (dragState.value.currentElement) {
      calculateGuideLines(dragState.value.currentElement)
    }
    
    // 注意：不再更新 startX/startY，保持使用绝对位置计算
  }
}

// 切换框选模式
const toggleSelectMode = () => {
  selectMode.value = !selectMode.value
  if (!selectMode.value) {
    // 退出框选模式时，重置选择状态
    selectedElements.value = []
    selectionBox.value.isActive = false
  }
}

// 处理鼠标释放
const handleMouseUp = () => {
  // 处理画布拖拽结束
  if (canvasDragState.value.isDragging) {
    handleCanvasDragEnd()
    return
  }

  if (dragState.value.isDragging) {
    // 只有在拖拽结束时才处理
    dragState.value.isDragging = false
    dragState.value.currentElement = null
    // 清除辅助参考线
    guideLinesState.value.visible = false
    guideLinesState.value.horizontal = []
    guideLinesState.value.vertical = []
    guideLinesState.value.distanceLabels = []
  } 
  else if (selectMode.value && selectionBox.value.isActive) {
    const { startX, startY, width, height } = selectionBox.value
    selectedElements.value = []

    // 全部使用 画布真实坐标 计算边界
    const left = Math.min(startX, startX + width)
    const right = Math.max(startX, startX + width)
    const top = Math.min(startY, startY + height)
    const bottom = Math.max(startY, startY + height)

    // 判断元素
    characters.value.forEach(elementGroup => {
      elementGroup.chars.forEach(char => {
        const w = char.size * 2.5
        const h = char.size * 2.5

        const cLeft = char.x
        const cTop = char.y
        const cRight = cLeft + w
        const cBottom = cTop + h

        // 碰撞判断
        if (
          cLeft < right && 
          cRight > left && 
          cTop < bottom && 
          cBottom > top
        ) {
          selectedElements.value.push(char)
        }
      })
    })

    if (selectedElements.value.length > 0) {
      selectedElement.value = selectedElements.value[0]
    }

    // 检测批量属性
    detectBatchProperties()

    selectionBox.value.isActive = false
  }
  // 非拖拽状态下不取消选中，保持选中状态以便操作属性面板
}

// 处理画布点击
const handleCanvasClick = (event) => {
  if (selectMode.value) {
    // 框选模式下，开始框选
    if (canvas.value) {
      const rect = canvas.value.getBoundingClientRect()
      const screenX = event.clientX - rect.left
      const screenY = event.clientY - rect.top
      
      // 将屏幕坐标转换为画布坐标
      const canvasCoords = screenToCanvas(screenX, screenY)
      
      selectionBox.value = {
        startX: canvasCoords.x, // 存储画布坐标
        startY: canvasCoords.y,
        width: 0,
        height: 0,
        isActive: true
      }
    }
  } else {
    // 正常模式下，点击空白处取消选中
    selectedElement.value = null
    selectedElements.value = []
  }
}

// 单字组件文本输入处理
const handleSingleCharTextInput = (targetElementGroup, inputText, element) => {
  // 保存当前元素的属性
  const currentFont = element.font
  const currentSize = element.size
  const currentColor = element.color
  const currentOpacity = element.opacity !== undefined ? element.opacity : 100
  const currentX = element.x
  const currentY = element.y
  const currentGridType = element.gridType
  const currentComponentType = element.componentType || componentTypes.SINGLE_CHAR
  const currentShowPinyinGrid = element.showPinyinGrid || false
  const currentAutoFillPinyin = element.autoFillPinyin || false

  // 单字组件：为每个文字创建独立的字符元素
  // 清空当前元素组
  targetElementGroup.chars = []

  for (let i = 0; i < inputText.length; i++) {
    const charText = inputText[i]
    const newChar = {
      id: generateUniqueId(),
      text: charText,
      font: currentFont,
      size: currentSize,
      color: currentColor,
      opacity: currentOpacity,
      x: currentX + (i * currentSize * 2.5), // 每个文字向右偏移
      y: currentY,
      gridType: currentGridType,
      showPinyinGrid: currentShowPinyinGrid,
      autoFillPinyin: currentAutoFillPinyin,
      componentType: currentComponentType
    }

    // 如果启用了自动填充拼音，填充拼音
    if (currentAutoFillPinyin) {
      fillPinyin(newChar)
    }

    targetElementGroup.chars.push(newChar)
  }

  // 选中第一个字符，即使输入为空也保持选中状态
  if (targetElementGroup.chars.length > 0) {
    selectedElement.value = targetElementGroup.chars[0]
    selectedElements.value = [targetElementGroup.chars[0]]
  } else {
    // 输入为空时，创建一个空字符元素，保持选中状态
    const emptyChar = {
      id: generateUniqueId(),
      text: '',
      font: currentFont,
      size: currentSize,
      color: currentColor,
      opacity: currentOpacity,
      x: currentX,
      y: currentY,
      gridType: currentGridType,
      showPinyinGrid: currentShowPinyinGrid,
      autoFillPinyin: currentAutoFillPinyin,
      componentType: currentComponentType
    }
    targetElementGroup.chars.push(emptyChar)
    selectedElement.value = emptyChar
    selectedElements.value = [emptyChar]
  }
}

// 描红组件文本输入处理
const handleTraceCharTextInput = (targetElementGroup, inputText, element) => {
  // 保存当前元素的属性
  const currentFont = element.font
  const currentSize = element.size
  const currentX = element.x
  const currentY = element.y
  const currentGridType = element.gridType
  const currentShowPinyinGrid = element.showPinyinGrid || false
  const currentAutoFillPinyin = element.autoFillPinyin || false
  const currentShowStrokeOrder = element.showStrokeOrder || false
  const currentTraceCount = element.traceCount || 4
  const currentGridCount = element.gridCount || 6

  // 描红组件：为每个文字创建一个描红组件
  // 清空当前元素组
  targetElementGroup.chars = []

  const pinyinGridHeight = currentSize * 2.5 * 0.4 // 拼音格高度为文字辅助框线高度的40%
  const charHeight = currentSize * 2.5 + pinyinGridHeight + 10 // 增加高度以容纳拼音格和笔顺栏

  for (let i = 0; i < inputText.length; i++) {
    const charText = inputText[i]
    const charWidth = currentSize * 2.5
    const gridCount = currentGridCount
    const totalWidth = charWidth * (1 + gridCount)

    // 创建第一个文字（带拼音格和笔顺栏）
    const firstChar = {
      id: generateUniqueId(),
      text: charText,
      font: currentFont,
      size: currentSize,
      color: '#000000', // 首个文字元素颜色设置为黑色
      opacity: 100, // 透明度100%
      traceOpacity: element.traceOpacity || element.opacity || 50, // 存储描红字的透明度设置，优先使用traceOpacity
      x: currentX, // 左对齐
      y: currentY + (i * charHeight), // 每个描红组件向下偏移
      gridType: currentGridType,
      showPinyinGrid: currentShowPinyinGrid,
      autoFillPinyin: currentAutoFillPinyin,
      showStrokeOrder: currentShowStrokeOrder,
      traceCount: currentTraceCount,
      gridCount: currentGridCount,
      componentType: componentTypes.TRACE_CHAR,
      isFirst: true,
      totalWidth: totalWidth // 存储总宽度，用于计算笔顺栏位置
    }

    // 如果启用了自动填充拼音，填充拼音
    if (firstChar.autoFillPinyin) {
      fillPinyin(firstChar)
    }

    targetElementGroup.chars.push(firstChar)

    // 创建其余的描红文字和占位框格（框格总数不包含首个文字）
    for (let j = 0; j < gridCount; j++) {
      const newChar = {
        id: generateUniqueId(),
        text: j < firstChar.traceCount ? firstChar.text : '',
        font: currentFont,
        size: currentSize,
        color: j < firstChar.traceCount ? '#FF0000' : 'transparent',
        opacity: j < firstChar.traceCount ? firstChar.traceOpacity : 100,
        x: firstChar.x + (j + 1) * charWidth,
        y: firstChar.y,
        gridType: currentGridType,
        showPinyinGrid: false,
        autoFillPinyin: false,
        showStrokeOrder: false,
        traceCount: currentTraceCount,
        gridCount: currentGridCount,
        componentType: componentTypes.SINGLE_CHAR,
        isFirst: false,
        pinyin: '',
        totalWidth: totalWidth
      }
      targetElementGroup.chars.push(newChar)
    }
  }

  // 选中第一个描红组件的第一个元素
  if (targetElementGroup.chars.length > 0) {
    selectedElement.value = targetElementGroup.chars[0]
    // 找到第一个描红组件的所有元素
    const traceChars = []
    let i = 0
    while (i < targetElementGroup.chars.length) {
      traceChars.push(targetElementGroup.chars[i])
      i++
      // 如果下一个元素是另一个描红组件的开始，就停止
      if (i < targetElementGroup.chars.length && targetElementGroup.chars[i].componentType === componentTypes.TRACE_CHAR) {
        break
      }
    }
    selectedElements.value = traceChars

    // 重新初始化笔画顺序
    nextTick(() => {
      initStrokeOrder(targetElementGroup.chars[0])
    })
  }
}

// 处理文本输入
const handleTextInput = (element, event) => {
  const inputText = event.target.value

  // 找到包含当前元素的元素组
  let targetElementGroup = null
  characters.value.forEach(elementGroup => {
    if (elementGroup.chars.some(char => char.id === element.id)) {
      targetElementGroup = elementGroup
    }
  })

  if (targetElementGroup) {
    // 记录历史
    recordHistory()

    // 检查是否是描红组件
    const currentComponentType = element.componentType || componentTypes.SINGLE_CHAR
    const isTraceChar = currentComponentType === componentTypes.TRACE_CHAR

    // 根据组件类型调用对应的处理函数
    if (isTraceChar) {
      handleTraceCharTextInput(targetElementGroup, inputText, element)
    } else {
      handleSingleCharTextInput(targetElementGroup, inputText, element)
    }
  }
}



// 生成水平标尺刻度
const generateHorizontalTicks = () => {
  const ticks = []
  for (let i = 0; i <= 1200; i += 10) {
    ticks.push(i)
  }
  return ticks
}

// 生成垂直标尺刻度
const generateVerticalTicks = () => {
  const ticks = []
  for (let i = 0; i <= 900; i += 10) {
    ticks.push(i)
  }
  return ticks
}

// 画布X → 屏幕X（用于选择框显示）
const canvasToScreenX = (x) => {
  if (!canvas.value) return 0
  return x * canvasScale.value + canvasOffset.value.x
}

// 画布Y → 屏幕Y（用于选择框显示）
const canvasToScreenY = (y) => {
  if (!canvas.value) return 0
  return y * canvasScale.value + canvasOffset.value.y
}

// 初始化
onMounted(() => {
  // 全局绑定键盘事件
  document.addEventListener('keydown', handleKeyDown)
  // 初始化模板列表
  initTemplates()
  // 加载用户信息
  loadUserInfo()
  // 初始化资料站数据
  initResourceStation()
  
  // 将初始化文字的位置调整到内容区内
  nextTick(() => {
    const area = contentArea.value
    const baseX = area.left + 50
    const baseY = area.top + 50
    const charWidth = 150 // 每个字的宽度，根据容器大小计算
    
    // 更新初始化文字的位置
    characters.value.forEach((elementGroup, index) => {
      // 第二行的文字（索引从9开始）
      if (index >= 9) {
        elementGroup.chars.forEach(char => {
          char.x = baseX + (index - 9) * charWidth
          char.y = baseY + 180 // 第二行的Y坐标
        })
      } else {
        elementGroup.chars.forEach(char => {
          char.x = baseX + index * charWidth
          char.y = baseY
        })
      }
    })
  })
})

// 清理事件监听器
onUnmounted(() => {
  document.removeEventListener('keydown', handleKeyDown)
})



// 填充拼音
const fillPinyin = (element) => {
  if (!element || !element.text) return
  
  console.log('Filling pinyin for element:', element.text)
  
  try {
    // 尝试使用pinyin库
    let pinyinText = ''
    
    // 逐字生成拼音
    for (let i = 0; i < element.text.length; i++) {
      const char = element.text[i]
      try {
        // 检查pinyin库是否可用
        const pinyinFunction = pinyin.default || pinyin
        if (typeof pinyinFunction === 'function') {
          console.log('Pinyin library is available')
          // 获取pinyin常量
          const pinyinConstants = pinyin.default || pinyin
          // 使用pinyin库生成拼音，带声调
          const pinyinArray = pinyinFunction(char, {
            style: pinyinConstants.STYLE_TONE || 1 // 使用STYLE_TONE或1作为后备
          })
          console.log('Pinyin array for', char, ':', pinyinArray)
          if (pinyinArray && pinyinArray[0] && pinyinArray[0][0]) {
            pinyinText += pinyinArray[0][0] + ' '
          } else {
            // 如果pinyin库无法生成拼音，使用原字符
            console.log('Pinyin array is empty for', char)
            pinyinText += char + ' '
          }
        } else {
          // 如果pinyin库不可用，使用简单的拼音映射
          console.log('Pinyin library is not available, using fallback map')
          const pinyinMap = {
            '人': 'rén',
            '生': 'shēng',
            '如': 'rú',
            '梦': 'mèng',
            '字': 'zì',
            '你': 'nǐ',
            '好': 'hǎo',
            '世': 'shì',
            '界': 'jiè'
          }
          if (pinyinMap[char]) {
            pinyinText += pinyinMap[char] + ' '
          } else {
            pinyinText += char + ' '
          }
        }
      } catch (e) {
        // 如果pinyin库出错，使用原字符
        console.error('Error using pinyin library for', char, ':', e)
        pinyinText += char + ' '
      }
    }
    
    pinyinText = pinyinText.trim()
    
    console.log('Pinyin text:', pinyinText)
    
    // 存储拼音到元素属性
    element.pinyin = pinyinText
    
    // 同时更新characters数组中的对应元素
    characters.value.forEach(elementGroup => {
      const charIndex = elementGroup.chars.findIndex(char => char.id === element.id)
      if (charIndex !== -1) {
        elementGroup.chars[charIndex].pinyin = pinyinText
      }
    })
    
    console.log('Element after filling pinyin:', element)
  } catch (error) {
    console.error('Error filling pinyin:', error)
    // 出错时使用默认值
    element.pinyin = 'pīn yīn'
    
    // 同时更新characters数组中的对应元素
    characters.value.forEach(elementGroup => {
      const charIndex = elementGroup.chars.findIndex(char => char.id === element.id)
      if (charIndex !== -1) {
        elementGroup.chars[charIndex].pinyin = 'pīn yīn'
      }
    })
  }
}

// 初始化笔画顺序
const initStrokeOrder = async (element) => {
  console.log('initStrokeOrder called with element:', element)
  if (!element || !element.text || !element.showStrokeOrder || !element.isFirst) {
    console.log('initStrokeOrder skipped:', { element, text: element?.text, showStrokeOrder: element?.showStrokeOrder, isFirst: element?.isFirst })
    return
  }
  
  await nextTick()
  
  const container = document.getElementById('stroke-' + element.id)
  console.log('initStrokeOrder container:', container)
  if (!container) {
    console.log('initStrokeOrder container not found:', 'stroke-' + element.id)
    return
  }
  
  try {
    // 清空容器
    container.innerHTML = ''
    
    // 计算容器宽度，确保笔画顺序能够完整显示
    const containerWidth = container.offsetWidth || 200
    const containerHeight = container.offsetHeight || 32
    console.log('initStrokeOrder container dimensions:', { width: containerWidth, height: containerHeight })
    
    // 加载字符数据
    HanziWriter.loadCharacterData(element.text).then(function(charData) {
      console.log('Character data loaded:', charData)
      const strokeCount = charData.strokes.length
      
      // 为每个笔画步骤创建一个显示区域
      for (let i = 0; i < strokeCount; i++) {
        const stepContainer = document.createElement('div')
        stepContainer.style.height = '100%'
        stepContainer.style.display = 'flex'
        stepContainer.style.alignItems = 'center'
        stepContainer.style.justifyContent = 'flex-start'
        stepContainer.style.boxSizing = 'border-box'
        stepContainer.id = 'stroke-step-' + element.id + '-' + i
        container.appendChild(stepContainer)
        
        // 渲染扇形笔画
        renderFanningStrokes(stepContainer, charData.strokes.slice(0, i + 1), containerHeight)
      }
    })
  } catch (error) {
    console.error('Error initializing stroke order:', error)
    // 显示错误信息
    container.innerHTML = '<div style="color: red; font-size: 12px; text-align: center;">笔画顺序加载失败</div>'
  }
}

// 渲染扇形笔画
function renderFanningStrokes(target, strokes, height) {
  const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg')
  svg.style.width = (height - 4) + 'px'
  svg.style.height = (height - 4) + 'px'
  svg.style.marginRight = '2px'
  target.appendChild(svg)
  
  const group = document.createElementNS('http://www.w3.org/2000/svg', 'g')
  
  // 设置变换属性，使字符在指定尺寸内渲染
  const transformData = HanziWriter.getScalingTransform(height - 4, height - 4)
  group.setAttributeNS(null, 'transform', transformData.transform)
  svg.appendChild(group)
  
  strokes.forEach(function(strokePath) {
    const path = document.createElementNS('http://www.w3.org/2000/svg', 'path')
    path.setAttributeNS(null, 'd', strokePath)
    // 样式化字符路径
    path.style.fill = '#FF0000'
    group.appendChild(path)
  })
}
// 打开PDF导出弹窗
const openPDFExportDialog = () => {
  try {
    // 找到画布元素
    const canvasElement = canvas.value
    if (!canvasElement) {
      console.error('Canvas element not found')
      return
    }
    
    // 找到画布区域元素 (.canvas-area)
    const canvasArea = canvasElement.querySelector('.canvas-area')
    if (!canvasArea) {
      console.error('Canvas area element not found')
      return
    }
    
    // 创建一个临时的容器来捕获画布内容
    const tempContainer = document.createElement('div')
    tempContainer.style.position = 'absolute'
    tempContainer.style.top = '-9999px'
    tempContainer.style.left = '-9999px'
    tempContainer.style.width = `${canvasSize.value.width}px`
    tempContainer.style.height = `${canvasSize.value.height}px`
    tempContainer.style.backgroundColor = 'white'
    
    // 复制画布区域内容到临时容器
    const canvasClone = canvasArea.cloneNode(true)
    canvasClone.style.transform = 'none'
    canvasClone.style.position = 'relative'
    canvasClone.style.left = '0'
    canvasClone.style.top = '0'
    canvasClone.style.width = `${canvasSize.value.width}px`
    canvasClone.style.height = `${canvasSize.value.height}px`
    canvasClone.style.backgroundColor = 'white'
    canvasClone.style.background = 'white'
    canvasClone.style.margin = '0'
    
    // 移除不需要导出的元素
    const elementsToRemove = canvasClone.querySelectorAll('.selection-box, .canvas-indicator, .snap-indicator, .ruler-indicator, .horizontal-ruler, .vertical-ruler, .ruler-corner')
    elementsToRemove.forEach(el => el.remove())
    
    // 移除中分线
    const centerLines = canvasClone.querySelectorAll('line[stroke="#006400"][stroke-dasharray="5,5"]')
    centerLines.forEach(el => el.remove())
    
    // 移除内容区、页眉、页脚的边框
    const contentArea = canvasClone.querySelector('[style*="border: 1px dashed blue"]')
    if (contentArea) {
      contentArea.style.border = 'none'
    }
    const headerFooterElements = canvasClone.querySelectorAll('[style*="border: 1px dashed green"]')
    headerFooterElements.forEach(el => {
      el.style.border = 'none'
    })
    
    // 强制设置所有子元素的背景色为白色或透明，防止灰色背景
    const allElements = canvasClone.querySelectorAll('*')
    allElements.forEach(el => {
      const computedStyle = window.getComputedStyle(el)
      const bgColor = computedStyle.backgroundColor
      // 如果元素有灰色背景，强制改为白色
      if (bgColor && (bgColor.includes('51, 51, 51') || bgColor.includes('333') || bgColor.includes('f5f5f5') || bgColor.includes('240, 240, 240'))) {
        el.style.backgroundColor = 'white'
      }
    })
    
    // 将克隆的画布添加到临时容器
    tempContainer.appendChild(canvasClone)
    document.body.appendChild(tempContainer)
    
    // 保存临时容器引用
    pdfExportDialog.value.tempContainer = tempContainer
    
    // 生成缩略图
    nextTick(() => {
      setTimeout(() => {
        html2canvas(tempContainer, {
          scale: 0.3, // 低分辨率用于缩略图
          useCORS: true,
          logging: false,
          letterRendering: true,
          backgroundColor: '#ffffff',
          allowTaint: true,
          windowWidth: canvasSize.value.width,
          windowHeight: canvasSize.value.height
        }).then((canvas) => {
          // 生成缩略图
          pdfExportDialog.value.thumbnail = canvas.toDataURL('image/jpeg', 0.7)
          // 显示弹窗
          pdfExportDialog.value.visible = true
        }).catch((error) => {
          console.error('Thumbnail generation error:', error)
          showNotification('生成预览图时出错，请重试', 'error')
          // 清理临时容器
          if (tempContainer.parentNode) {
            tempContainer.parentNode.removeChild(tempContainer)
          }
          pdfExportDialog.value.tempContainer = null
        })
      }, 200)
    })
  } catch (error) {
    console.error('PDF export dialog error:', error)
    showNotification('打开导出对话框时出错，请重试', 'error')
  }
}

// 关闭PDF导出弹窗
const closePDFExportDialog = () => {
  pdfExportDialog.value.visible = false
  pdfExportDialog.value.thumbnail = ''
  // 清理临时容器
  if (pdfExportDialog.value.tempContainer && pdfExportDialog.value.tempContainer.parentNode) {
    pdfExportDialog.value.tempContainer.parentNode.removeChild(pdfExportDialog.value.tempContainer)
  }
  pdfExportDialog.value.tempContainer = null
}

// 确认导出PDF
const confirmExportPDF = () => {
  const tempContainer = pdfExportDialog.value.tempContainer
  if (!tempContainer) {
    showNotification('预览数据已丢失，请重新打开导出对话框', 'error')
    return
  }
  
  const { filename, quality, scale, compress } = pdfExportDialog.value
  
  // 使用html2canvas捕获临时容器
  html2canvas(tempContainer, {
    scale: scale,
    useCORS: true,
    logging: false,
    letterRendering: true,
    backgroundColor: '#ffffff',
    allowTaint: true,
    useExif: true,
    windowWidth: canvasSize.value.width,
    windowHeight: canvasSize.value.height
  }).then((canvas) => {
    // 创建PDF
    const pdf = new jsPDF({
      unit: 'px',
      format: [canvasSize.value.width, canvasSize.value.height],
      orientation: canvasSize.value.width > canvasSize.value.height ? 'landscape' : 'portrait',
      compress: compress
    })
    
    // 计算图像在PDF中的尺寸
    const imgWidth = canvasSize.value.width
    const imgHeight = canvasSize.value.height
    
    // 使用canvas.toBlob获取压缩后的图像数据
    canvas.toBlob((blob) => {
      const reader = new FileReader()
      reader.onloadend = function() {
        const imgData = reader.result
        // 添加图像到PDF
        pdf.addImage(imgData, 'JPEG', 0, 0, imgWidth, imgHeight, undefined, compress ? 'FAST' : 'NONE')
        
        // 保存PDF
        pdf.save(`${filename}.pdf`)
        
        // 关闭弹窗并清理
        closePDFExportDialog()
      }
      reader.readAsDataURL(blob)
    }, 'image/jpeg', quality / 100)
  }).catch((error) => {
    console.error('PDF export error:', error)
    showNotification('导出PDF时出错，请重试', 'error')
  })
}

// 导出为PDF（兼容旧版本，直接打开弹窗）
const exportToPDF = () => {
  openPDFExportDialog()
}

// 打开保存模板弹窗
const openSaveTemplateDialog = () => {
  try {
    // 找到画布元素
    const canvasElement = canvas.value
    if (!canvasElement) {
      console.error('Canvas element not found')
      return
    }
    
    // 找到画布区域元素 (.canvas-area)
    const canvasArea = canvasElement.querySelector('.canvas-area')
    if (!canvasArea) {
      console.error('Canvas area element not found')
      return
    }
    
    // 创建一个临时的容器来捕获画布内容
    const tempContainer = document.createElement('div')
    tempContainer.style.position = 'absolute'
    tempContainer.style.top = '-9999px'
    tempContainer.style.left = '-9999px'
    tempContainer.style.width = `${canvasSize.value.width}px`
    tempContainer.style.height = `${canvasSize.value.height}px`
    tempContainer.style.backgroundColor = 'white'
    
    // 复制画布区域内容到临时容器
    const canvasClone = canvasArea.cloneNode(true)
    canvasClone.style.transform = 'none'
    canvasClone.style.position = 'relative'
    canvasClone.style.left = '0'
    canvasClone.style.top = '0'
    canvasClone.style.width = `${canvasSize.value.width}px`
    canvasClone.style.height = `${canvasSize.value.height}px`
    canvasClone.style.backgroundColor = 'white'
    canvasClone.style.background = 'white'
    canvasClone.style.margin = '0'
    
    // 移除不需要的元素
    const elementsToRemove = canvasClone.querySelectorAll('.selection-box, .canvas-indicator, .snap-indicator, .ruler-indicator, .horizontal-ruler, .vertical-ruler, .ruler-corner')
    elementsToRemove.forEach(el => el.remove())
    
    // 强制设置所有子元素的背景色为白色或透明，防止灰色背景
    const allElements = canvasClone.querySelectorAll('*')
    allElements.forEach(el => {
      const computedStyle = window.getComputedStyle(el)
      const bgColor = computedStyle.backgroundColor
      // 如果元素有灰色背景，强制改为白色
      if (bgColor && (bgColor.includes('51, 51, 51') || bgColor.includes('333') || bgColor.includes('f5f5f5') || bgColor.includes('240, 240, 240'))) {
        el.style.backgroundColor = 'white'
      }
    })
    
    // 将克隆的画布添加到临时容器
    tempContainer.appendChild(canvasClone)
    document.body.appendChild(tempContainer)
    
    // 保存临时容器引用
    saveTemplateDialog.value.tempContainer = tempContainer
    
    // 生成缩略图
    nextTick(() => {
      setTimeout(() => {
        html2canvas(tempContainer, {
          scale: 0.3, // 低分辨率用于缩略图
          useCORS: true,
          logging: false,
          letterRendering: true,
          backgroundColor: '#ffffff',
          allowTaint: true,
          windowWidth: canvasSize.value.width,
          windowHeight: canvasSize.value.height
        }).then((canvas) => {
          // 生成缩略图
          saveTemplateDialog.value.thumbnail = canvas.toDataURL('image/jpeg', 0.7)
          // 显示弹窗
          saveTemplateDialog.value.visible = true
        }).catch((error) => {
          console.error('Thumbnail generation error:', error)
          showNotification('生成预览图时出错，请重试', 'error')
          // 清理临时容器
          if (tempContainer.parentNode) {
            tempContainer.parentNode.removeChild(tempContainer)
          }
          saveTemplateDialog.value.tempContainer = null
        })
      }, 200)
    })
  } catch (error) {
    console.error('Save template dialog error:', error)
    showNotification('打开保存对话框时出错，请重试', 'error')
  }
}

// 关闭保存模板弹窗
const closeSaveTemplateDialog = () => {
  saveTemplateDialog.value.visible = false
  saveTemplateDialog.value.thumbnail = ''
  saveTemplateDialog.value.filename = '模板'
  saveTemplateDialog.value.description = ''
  // 清理临时容器
  if (saveTemplateDialog.value.tempContainer && saveTemplateDialog.value.tempContainer.parentNode) {
    saveTemplateDialog.value.tempContainer.parentNode.removeChild(saveTemplateDialog.value.tempContainer)
  }
  saveTemplateDialog.value.tempContainer = null
}

// 保存模板
const saveTemplate = () => {
  const { filename, description, thumbnail } = saveTemplateDialog.value
  
  if (!filename || filename.trim() === '') {
    showNotification('请输入模板名称', 'info')
    return
  }
  
  // 创建模板数据
  const template = {
    id: generateUniqueId(),
    name: filename,
    description: description,
    thumbnail: thumbnail,
    canvasSize: { ...canvasSize.value },
    characters: JSON.parse(JSON.stringify(characters.value)),
    createdAt: new Date().toISOString()
  }
  
  // 添加到模板列表
  templates.value.unshift(template) // 新模板放在最前面
  
  // 保存到本地存储
  localStorage.setItem('shutie-templates', JSON.stringify(templates.value))
  
  // 关闭弹窗
  closeSaveTemplateDialog()
  
  // 提示保存成功
  showNotification('模板保存成功！')
}

// 加载模板
const loadTemplate = (template) => {
  // 确认加载
  if (confirm(`确定要加载模板 "${template.name}" 吗？当前未保存的内容将会丢失。`)) {
    // 加载模板数据
    canvasSize.value = { ...template.canvasSize }
    characters.value = JSON.parse(JSON.stringify(template.characters))
    
    // 切换到设计页面
    activePage.value = 'design'
    
    // 记录历史
    recordHistory()
  }
}

// 删除模板
const deleteTemplate = (templateId) => {
  showConfirmDialog({
    title: '确认删除',
    message: '确定要删除这个模板吗？',
    confirmText: '确定',
    cancelText: '取消',
    onConfirm: () => {
      templates.value = templates.value.filter(template => template.id !== templateId)
      // 保存到本地存储
      localStorage.setItem('shutie-templates', JSON.stringify(templates.value))
      // 显示删除成功提示
      showNotification('模板删除成功！')
    }
  })
}

// 初始化模板列表
const initTemplates = () => {
  const savedTemplates = localStorage.getItem('shutie-templates')
  if (savedTemplates) {
    try {
      templates.value = JSON.parse(savedTemplates)
      // 按创建时间排序（最新的在前面）
      templates.value.sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
    } catch (error) {
      console.error('Failed to load templates:', error)
      templates.value = []
    }
  }
}

// 保存用户信息
const saveUserInfo = () => {
  localStorage.setItem('shutie-user-info', JSON.stringify(userInfo.value))
  showNotification('信息保存成功！')
  isEditingInfo.value = false
}

// 切换编辑状态
const toggleEditInfo = () => {
  isEditingInfo.value = !isEditingInfo.value
}

// 加载用户信息
const loadUserInfo = () => {
  const savedUserInfo = localStorage.getItem('shutie-user-info')
  if (savedUserInfo) {
    try {
      userInfo.value = JSON.parse(savedUserInfo)
    } catch (error) {
      console.error('Failed to load user info:', error)
    }
  }
}

// 加载资料站模板
const loadResourceStationTemplates = () => {
  const savedTemplates = localStorage.getItem('shutie-resource-station-templates')
  if (savedTemplates) {
    try {
      resourceStationTemplates.value = JSON.parse(savedTemplates)
    } catch (error) {
      console.error('Failed to load resource station templates:', error)
    }
  }
}

// 加载用户发布的模板
const loadUserPublishedTemplates = () => {
  const savedPublished = localStorage.getItem('shutie-user-published-templates')
  if (savedPublished) {
    try {
      userPublishedTemplates.value = JSON.parse(savedPublished)
    } catch (error) {
      console.error('Failed to load user published templates:', error)
    }
  }
}

// 加载用户收藏的模板
const loadUserCollections = () => {
  const savedCollections = localStorage.getItem('shutie-user-collections')
  if (savedCollections) {
    try {
      userCollections.value = JSON.parse(savedCollections)
    } catch (error) {
      console.error('Failed to load user collections:', error)
    }
  }
}

// 发布模板到资料站
const publishTemplate = () => {
  if (!publishDialog.value.templateId) return
  
  const template = templates.value.find(t => t.id === publishDialog.value.templateId)
  if (!template) return
  
  const publishedTemplate = {
    ...template,
    author: userInfo.value.account || '匿名用户',
    publishDate: new Date().toISOString(),
    views: 0,
    saves: 0,
    tags: {
      grade: publishForm.value.grade,
      subject: publishForm.value.subject,
      province: publishForm.value.province,
      city: publishForm.value.city,
      school: publishForm.value.school,
      type: publishForm.value.type
    }
  }
  
  // 添加到资料站模板列表
  resourceStationTemplates.value.unshift(publishedTemplate)
  
  // 添加到用户发布列表
  userPublishedTemplates.value.unshift(publishedTemplate)
  
  // 保存到本地存储
  localStorage.setItem('shutie-resource-station-templates', JSON.stringify(resourceStationTemplates.value))
  localStorage.setItem('shutie-user-published-templates', JSON.stringify(userPublishedTemplates.value))
  
  // 关闭弹窗
  publishDialog.value.visible = false
  
  // 显示成功提示
  showNotification('模板发布成功！')
}

// 打开发布模板弹窗
const openPublishDialog = (templateId) => {
  publishDialog.value = {
    visible: true,
    templateId: templateId
  }
  
  // 重置发布表单
  publishForm.value = {
    grade: '',
    subject: '',
    province: '',
    city: '',
    school: '',
    type: ''
  }
}

// 关闭发布模板弹窗
const closePublishDialog = () => {
  publishDialog.value.visible = false
  publishDialog.value.templateId = null
}

// 收藏模板
const collectTemplate = (template) => {
  // 检查是否已经收藏
  const isCollected = userCollections.value.some(t => t.id === template.id)
  if (isCollected) {
    showNotification('该模板已收藏！')
    return
  }
  
  // 添加到收藏列表
  userCollections.value.unshift(template)
  
  // 保存到本地存储
  localStorage.setItem('shutie-user-collections', JSON.stringify(userCollections.value))
  
  // 显示成功提示
  showNotification('模板收藏成功！')
}

// 保存资料站模板到我的模板
const saveResourceTemplate = (template) => {
  showConfirmDialog({
    title: '确认保存',
    message: '确定要保存该模板到我的模板吗？',
    confirmText: '确定',
    cancelText: '取消',
    onConfirm: () => {
      // 创建模板数据
      const newTemplate = {
        id: generateUniqueId(),
        name: template.name,
        description: template.description,
        thumbnail: template.thumbnail,
        canvasSize: { ...template.canvasSize },
        characters: JSON.parse(JSON.stringify(template.characters)),
        createdAt: new Date().toISOString(),
        author: template.author
      }
      
      // 添加到模板列表
      templates.value.unshift(newTemplate)
      
      // 保存到本地存储
      localStorage.setItem('shutie-templates', JSON.stringify(templates.value))
      
      // 显示成功提示
      showNotification('模板保存成功！')
    }
  })
}

// 搜索资料站模板
const searchResourceTemplates = (templates) => {
  if (!searchKeyword.value) {
    return templates
  }
  
  const keyword = searchKeyword.value.toLowerCase()
  return templates.filter(template => {
    // 搜索标题
    if (template.name.toLowerCase().includes(keyword)) return true
    // 搜索描述
    if (template.description && template.description.toLowerCase().includes(keyword)) return true
    // 搜索标签
    if (template.tags) {
      for (const [key, value] of Object.entries(template.tags)) {
        if (value && value.toLowerCase().includes(keyword)) return true
      }
    }
    return false
  })
}

// 筛选资料站模板
const filterResourceTemplates = () => {
  let filteredTemplates = resourceStationTemplates.value
  
  // 按年级筛选
  if (filterOptions.value.grade) {
    filteredTemplates = filteredTemplates.filter(template => 
      template.tags && template.tags.grade === filterOptions.value.grade
    )
  }
  
  // 按学科筛选
  if (filterOptions.value.subject) {
    filteredTemplates = filteredTemplates.filter(template => 
      template.tags && template.tags.subject === filterOptions.value.subject
    )
  }
  
  // 按省份筛选
  if (filterOptions.value.province) {
    filteredTemplates = filteredTemplates.filter(template => 
      template.tags && template.tags.province === filterOptions.value.province
    )
  }
  
  // 按城市筛选
  if (filterOptions.value.city) {
    filteredTemplates = filteredTemplates.filter(template => 
      template.tags && template.tags.city === filterOptions.value.city
    )
  }
  
  // 按类型筛选
  if (filterOptions.value.type) {
    filteredTemplates = filteredTemplates.filter(template => 
      template.tags && template.tags.type === filterOptions.value.type
    )
  }
  
  // 按搜索关键词筛选
  filteredTemplates = searchResourceTemplates(filteredTemplates)
  
  return filteredTemplates
}

// 计算属性：筛选和搜索后的模板列表
const filteredAndSearchedTemplates = computed(() => {
  return filterResourceTemplates()
})

// 初始化资料站数据
const initResourceStation = () => {
  loadResourceStationTemplates()
  loadUserPublishedTemplates()
  loadUserCollections()
}

// 显示提示框
const showNotification = (message, type = 'success') => {
  notification.value = {
    visible: true,
    message: message,
    type: type
  }
  
  // 3秒后自动关闭
  setTimeout(() => {
    notification.value.visible = false
  }, 3000)
}

// 显示确认对话框
const showConfirmDialog = (options) => {
  confirmDialog.value = {
    visible: true,
    title: options.title || '确认操作',
    message: options.message || '确定要执行此操作吗？',
    confirmText: options.confirmText || '确定',
    cancelText: options.cancelText || '取消',
    onConfirm: options.onConfirm || null,
    onCancel: options.onCancel || null
  }
}

// 处理确认对话框的确认按钮点击
const handleConfirm = () => {
  if (confirmDialog.value.onConfirm) {
    confirmDialog.value.onConfirm()
  }
  confirmDialog.value.visible = false
}

// 处理确认对话框的取消按钮点击
const handleCancel = () => {
  if (confirmDialog.value.onCancel) {
    confirmDialog.value.onCancel()
  }
  confirmDialog.value.visible = false
}

// 生成刻度数组
const horizontalTicks = generateHorizontalTicks()
const verticalTicks = generateVerticalTicks()

// 表情选择栏状态
const emojiPicker = ref({
  visible: false,
  x: 0,
  y: 0,
  targetChar: null
})

// 处理双击事件
const handleDoubleClick = (char, event) => {
  if (char.componentType === componentTypes.EMOJI_CHAR) {
    // 显示表情选择栏
    const rect = event.target.getBoundingClientRect()
    emojiPicker.value = {
      visible: true,
      x: rect.left,
      y: rect.bottom + 10,
      targetChar: char
    }
  }
}

// 选择表情
const selectEmoji = (emoji) => {
  if (emojiPicker.value.targetChar) {
    emojiPicker.value.targetChar.text = emoji
    updateProperty('text', emoji, emojiPicker.value.targetChar)
    emojiPicker.value.visible = false
  }
}

// 关闭表情选择栏
const closeEmojiPicker = () => {
  emojiPicker.value.visible = false
}


</script>

<template>
  <div class="app-container" @mousemove="handleMouseMove" @mouseup="handleMouseUp" @click="closeContextMenu; closeEmojiPicker">
    <!-- 顶部工具栏 -->
    <header class="toolbar">
      <h1>亲育书帖</h1>
      <div class="toolbar-buttons">
        <button @click="activePage = 'design'" :class="['toolbar-button', { 'active': activePage === 'design' }]">设计</button>
        <button @click="activePage = 'my-space'" :class="['toolbar-button', { 'active': activePage === 'my-space' }]">我的空间</button>
        <button @click="activePage = 'resource-station'" :class="['toolbar-button', { 'active': activePage === 'resource-station' }]">资料站</button>
        <button v-show="activePage === 'design'" @click="openSaveTemplateDialog" class="toolbar-button">保存模板</button>
        <button v-show="activePage === 'design'" @click="undo" :disabled="historyIndex <= 0" class="toolbar-button">撤销</button>
        <button v-show="activePage === 'design'" @click="deleteElement" :disabled="!selectedElement && selectedElements.length === 0" class="toolbar-button">删除选中</button>
        <button v-show="activePage === 'design'" @click="toggleSelectMode" :class="['toolbar-button', { 'active': selectMode }]">框选模式</button>
        <button v-show="activePage === 'design'" @click="exportToPDF" class="toolbar-button">导出为PDF</button>
      </div>
    </header>

    <!-- 主内容区 -->
    <div class="main-content">
      <!-- 设计页面 -->
      <div v-show="activePage === 'design'" style="display: flex; width: 100%; height: 100%;">
        <!-- 左侧面板容器 -->
        <div class="left-panel-container">
          <!-- 组件库面板 -->
          <div class="component-library-panel">
            <h3>组件库</h3>
            <div class="component-list">
              <div 
                v-for="component in componentLibrary" 
                :key="component.id"
                class="component-item"
                @click="addComponentFromLibrary(component.id)"
                draggable="true"
                @dragstart="handleDragStart($event, component.id)"
              >
                <div v-if="component.id === 'trace-char'" class="component-icon" style="color: #FF0000; opacity: 0.5;">描</div>
                <div v-else class="component-icon">{{ component.icon }}</div>
                <div class="component-info">
                  <div class="component-name">{{ component.name }}</div>
                </div>
              </div>
            </div>
          </div>
          
          <!-- 属性设置面板 -->
          <div class="property-panel">
            <!-- Tab切换 -->
            <div class="tab-container">
              <div 
                class="tab-item" 
                :class="{ active: activeTab === 'properties' }" 
                @click="activeTab = 'properties'"
              >
                属性配置
              </div>
              <div 
                class="tab-item" 
                :class="{ active: activeTab === 'canvas' }" 
                @click="activeTab = 'canvas'"
              >
                画布设置
              </div>
            </div>
            
            <!-- Tab内容 -->
            <div class="tab-content">
              <!-- 属性配置Tab -->
              <div v-show="activeTab === 'properties'">
                <!-- 批量修改面板 - 仅在框选模式下显示 -->
                <div v-if="selectMode && selectedElements.length > 1" class="property-group batch-edit-panel">
                  <h3>📋 批量修改</h3>
                  <div class="batch-edit-info">
                    <div class="batch-edit-count">已选中 {{ selectedElements.length }} 个元素</div>
                    <div v-if="!batchEditState.allTraceChars" class="batch-edit-note">
                      提示：不同类型组件的属性可能会有差异
                    </div>
                  </div>
                  
                  <!-- 字体 -->
                  <div class="property-item">
                    <label>字体:</label>
                    <select 
                      :disabled="!batchEditState.properties.font"
                      @change="updateBatchProperty('font', $event.target.value)"
                    >
                      <option v-for="font in fontOptions" :key="font" :value="font" :selected="batchEditState.properties.font === font">
                        {{ font }}
                      </option>
                    </select>
                    <span v-if="!batchEditState.properties.font" class="property-note">多种字体</span>
                  </div>
                  
                  <!-- 字号 -->
                  <div class="property-item">
                    <label>字号:</label>
                    <input 
                      type="number" 
                      :value="batchEditState.properties.size || ''"
                      :disabled="!batchEditState.properties.size"
                      @input="updateBatchProperty('size', parseInt($event.target.value))"
                      min="20"
                      max="200"
                    />
                    <span v-if="!batchEditState.properties.size" class="property-note">多种字号</span>
                  </div>
                  
                  <!-- 描红字颜色 -->
                  <div class="property-item">
                    <label>描红字颜色:</label>
                    <input 
                      type="color" 
                      :value="batchEditState.properties.color || '#FF0000'"
                      :disabled="!batchEditState.properties.color"
                      @input="updateBatchProperty('color', $event.target.value)"
                    />
                    <span v-if="!batchEditState.properties.color" class="property-note">多种颜色</span>
                  </div>
                  
                  <!-- 透明度 -->
                  <div class="property-item">
                    <label>透明度 (%):</label>
                    <input 
                      type="number" 
                      :value="batchEditState.properties.opacity || ''"
                      :disabled="!batchEditState.properties.opacity"
                      @input="updateBatchProperty('opacity', parseInt($event.target.value))"
                      min="0"
                      max="100"
                    />
                    <span v-if="!batchEditState.properties.opacity" class="property-note">多种透明度</span>
                  </div>
                  
                  <!-- 自动填充拼音 -->
                  <div class="property-item">
                    <label>自动填充拼音:</label>
                    <input 
                      type="checkbox" 
                      :checked="batchEditState.properties.autoFillPinyin === true"
                      :disabled="batchEditState.properties.autoFillPinyin === null"
                      @change="updateBatchProperty('autoFillPinyin', $event.target.checked)"
                    />
                    <span v-if="batchEditState.properties.autoFillPinyin === null" class="property-note">多种设置</span>
                  </div>
                  
                  <!-- 显示拼音格 -->
                  <div class="property-item">
                    <label>显示拼音格:</label>
                    <input 
                      type="checkbox" 
                      :checked="batchEditState.properties.showPinyinGrid === true"
                      :disabled="batchEditState.properties.showPinyinGrid === null"
                      @change="updateBatchProperty('showPinyinGrid', $event.target.checked)"
                    />
                    <span v-if="batchEditState.properties.showPinyinGrid === null" class="property-note">多种设置</span>
                  </div>
                  
                  <!-- 辅助格线类型 -->
                  <div class="property-item">
                    <label>辅助格线:</label>
                    <select 
                      :disabled="!batchEditState.properties.gridType"
                      @change="updateBatchProperty('gridType', $event.target.value)"
                    >
                      <option v-for="type in gridTypes" :key="type" :value="type" :selected="batchEditState.properties.gridType === type">
                        {{ type }}
                      </option>
                    </select>
                    <span v-if="!batchEditState.properties.gridType" class="property-note">多种类型</span>
                  </div>
                  
                  <!-- 描红组件特殊属性 -->
                  <div v-if="batchEditState.allTraceChars" class="property-item">
                    <label>显示笔画顺序:</label>
                    <input 
                      type="checkbox" 
                      :checked="batchEditState.properties.showStrokeOrder === true"
                      :disabled="batchEditState.properties.showStrokeOrder === null"
                      @change="updateBatchProperty('showStrokeOrder', $event.target.checked)"
                    />
                    <span v-if="batchEditState.properties.showStrokeOrder === null" class="property-note">多种设置</span>
                  </div>
                  
                  <!-- 描红数量 -->
                  <div v-if="batchEditState.allTraceChars" class="property-item">
                    <label>描红数量:</label>
                    <input 
                      type="number" 
                      :value="batchEditState.properties.traceCount || ''"
                      :disabled="!batchEditState.properties.traceCount"
                      @input="updateBatchProperty('traceCount', parseInt($event.target.value) || 0)"
                      min="1"
                      max="10"
                    />
                    <span v-if="!batchEditState.properties.traceCount" class="property-note">多种设置</span>
                  </div>
                  
                  <!-- 框格数量 -->
                  <div v-if="batchEditState.allTraceChars" class="property-item">
                    <label>框格数量:</label>
                    <input 
                      type="number" 
                      :value="batchEditState.properties.gridCount || ''"
                      :disabled="!batchEditState.properties.gridCount"
                      @input="updateBatchProperty('gridCount', parseInt($event.target.value) || 0)"
                      min="1"
                      max="10"
                    />
                    <span v-if="!batchEditState.properties.gridCount" class="property-note">多种设置</span>
                  </div>
                </div>
                
                <!-- 单个元素属性设置 - 在非框选模式或选中单个元素时显示 -->
                <h3 v-if="!selectMode || selectedElements.length <= 1">属性设置</h3>
                <div v-if="selectedElement && (!selectMode || selectedElements.length <= 1)" class="property-group">
                  <!-- emoji组件属性 -->
                  <div v-if="selectedElement.componentType === componentTypes.EMOJI_CHAR">
                    <div class="property-item">
                      <label>表情选择:</label>
                      <div class="emoji-picker">
                        <!-- 分类标签 -->
                        <div class="emoji-categories">
                          <button 
                            v-for="(category, index) in emojiCategories" 
                            :key="index"
                            class="emoji-category-btn"
                            :class="{ active: selectedEmojiCategory === index }"
                            @click="selectedEmojiCategory = index"
                          >
                            {{ category.name }}
                          </button>
                        </div>
                        <!-- 表情网格 -->
                        <div class="emoji-grid">
                          <span 
                            v-for="emoji in emojiCategories[selectedEmojiCategory].emojis" 
                            :key="emoji"
                            class="emoji-item"
                            @click="updateProperty('text', emoji)"
                          >
                            {{ emoji }}
                          </span>
                        </div>
                      </div>
                    </div>
                    <div class="property-item">
                      <label>大小:</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.size"
                        @input="updateProperty('size', selectedElement.size)"
                        min="20"
                        max="200"
                      />
                    </div>
                    <div class="property-item">
                      <label>透明度 (%):</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.opacity"
                        @input="updateProperty('opacity', parseInt($event.target.value))"
                        min="0"
                        max="100"
                      />
                    </div>
                    <div class="property-item">
                      <label>位置 X:</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.x"
                        @input="updateProperty('x', selectedElement.x)"
                        step="0.001"
                      />
                    </div>
                    <div class="property-item">
                      <label>位置 Y:</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.y"
                        @input="updateProperty('y', selectedElement.y)"
                        step="0.001"
                      />
                    </div>
                    <div class="property-item">
                      <label>辅助格线:</label>
                      <select 
                        v-model="selectedElement.gridType"
                        @change="updateProperty('gridType', selectedElement.gridType)"
                      >
                        <option v-for="type in gridTypes" :key="type" :value="type">{{ type }}</option>
                      </select>
                    </div>
                  </div>
                  
                  <!-- 其他组件属性 -->
                  <div v-else>
                    <div class="property-item">
                      <label>文本:</label>
                      <input 
                        type="text" 
                        v-model="selectedElement.text"
                        @input="handleTextInput(selectedElement, $event)"
                      />
                    </div>
                    <div class="property-item batch-input-container">
                      <label>批量输入:</label>
                      <div class="batch-input-wrapper">
                        <textarea 
                          v-model="batchInputText"
                          placeholder="输入多个文字，如：你好世界"
                          class="batch-input-textarea"
                        ></textarea>
                        <button @click="handleBatchInput" class="batch-input-button">生成</button>
                      </div>
                    </div>
                    <div class="property-item">
                      <label>字体:</label>
                      <select 
                        v-model="selectedElement.font"
                        @change="updateProperty('font', selectedElement.font)"
                      >
                        <option v-for="font in fontOptions" :key="font" :value="font">{{ font }}</option>
                      </select>
                    </div>
                    <div class="property-item">
                      <label>大小:</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.size"
                        @input="updateProperty('size', selectedElement.size)"
                        min="8"
                        max="120"
                      />
                    </div>
                    <div class="property-item">
                      <label>描红字颜色:</label>
                      <input 
                        type="color" 
                        :value="selectedElement.componentType === componentTypes.TRACE_CHAR ? '#FF0000' : selectedElement.color"
                        @input="updateProperty('color', $event.target.value)"
                      />
                    </div>
                    <div class="property-item">
                      <label>透明度 (%):</label>
                      <input 
                        type="number" 
                        :value="selectedElement.componentType === componentTypes.TRACE_CHAR ? (selectedElement.traceOpacity || 70) : selectedElement.opacity"
                        @input="updateProperty('opacity', parseInt($event.target.value))"
                        min="0"
                        max="100"
                      />
                    </div>
                    <div class="property-item">
                      <label>位置 X:</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.x"
                        @input="updateProperty('x', selectedElement.x)"
                        step="0.001"
                      />
                    </div>
                    <div class="property-item">
                      <label>位置 Y:</label>
                      <input 
                        type="number" 
                        v-model.number="selectedElement.y"
                        @input="updateProperty('y', selectedElement.y)"
                        step="0.001"
                      />
                    </div>
                    <div class="property-item">
                      <label>辅助格线:</label>
                      <select 
                        v-model="selectedElement.gridType"
                        @change="updateProperty('gridType', selectedElement.gridType)"
                      >
                        <option v-for="type in gridTypes" :key="type" :value="type">{{ type }}</option>
                      </select>
                    </div>

                    <div class="property-item">
                      <label>显示拼音格:</label>
                      <input 
                        type="checkbox" 
                        v-model="selectedElement.showPinyinGrid"
                        @change="updateProperty('showPinyinGrid', selectedElement.showPinyinGrid)"
                      />
                    </div>
                    <div class="property-item">
                      <label>自动填充拼音:</label>
                      <input 
                        type="checkbox" 
                        v-model="selectedElement.autoFillPinyin"
                        @change="updateProperty('autoFillPinyin', selectedElement.autoFillPinyin); if (selectedElement.autoFillPinyin) { selectedElement.showPinyinGrid = true; updateProperty('showPinyinGrid', true); fillPinyin(selectedElement); }"
                      />
                    </div>
                  <!-- 描红组件特有属性 -->
                  <div v-if="selectedElement.componentType === componentTypes.TRACE_CHAR" class="property-item">
                    <label>描红数量:</label>
                    <input 
                      type="number" 
                      v-model.number="selectedElement.traceCount"
                      @input="updateProperty('traceCount', selectedElement.traceCount)"
                      min="1"
                      max="10"
                    />
                  </div>
                  <div v-if="selectedElement.componentType === componentTypes.TRACE_CHAR" class="property-item">
                    <label>框格总数:</label>
                    <input 
                      type="number" 
                      v-model.number="selectedElement.gridCount"
                      @input="updateProperty('gridCount', selectedElement.gridCount)"
                      min="1"
                      max="20"
                    />
                  </div>
                  <div v-if="selectedElement.componentType === componentTypes.TRACE_CHAR" class="property-item">
                    <label>显示笔画顺序:</label>
                    <input 
                      type="checkbox" 
                      v-model="selectedElement.showStrokeOrder"
                      @change="updateProperty('showStrokeOrder', selectedElement.showStrokeOrder); if (selectedElement.showStrokeOrder) { initStrokeOrder(selectedElement); }"
                    />
                  </div>
                  <div class="property-item">
                    <label>组件类型:</label>
                    <input 
                      type="text" 
                      :value="selectedElement.componentType"
                      readonly
                    />
                  </div>
                  </div>
                </div>
                <div v-else class="no-selection">
                  请选择一个元素进行编辑
                </div>
              </div>
              
              <!-- 画布设置Tab -->
              <div v-show="activeTab === 'canvas'">
                <h3>画布设置</h3>
                <div class="property-group">
                  <div class="property-item">
                    <label>画布尺寸:</label>
                    <select v-model="selectedCanvasSizeIndex" @change="changeCanvasSize(canvasSizeOptions[selectedCanvasSizeIndex])">
                      <option v-for="(option, index) in canvasSizeOptions" :key="index" :value="index">
                        {{ option.name }}
                      </option>
                    </select>
                  </div>
                  <div class="property-item">
                    <label>画布方向:</label>
                    <select v-model="canvasOrientation" @change="changeCanvasOrientation">
                      <option value="portrait">竖排</option>
                      <option value="landscape">横排</option>
                    </select>
                  </div>
                </div>
                
                <div class="property-group">
                  <h3>Logo栏设置</h3>
                  <div class="property-item">
                    <label>Logo文字:</label>
                    <input type="text" v-model="logoSettings.text" placeholder="输入Logo文字">
                  </div>
                  <div class="property-item">
                    <label>字体大小:</label>
                    <input type="number" v-model.number="logoSettings.fontSize" min="10" :max="maxLogoFontSize" placeholder="输入字体大小">
                    <span class="property-note">上限: {{ maxLogoFontSize }}px (100%页眉高度)</span>
                  </div>
                </div>
                
                <div class="property-group">
                  <h3>页脚文本栏设置</h3>
                  <div class="property-item">
                    <label>左文本栏:</label>
                    <input type="text" v-model="footerLeftText" placeholder="输入左文本栏内容">
                  </div>
                  <div class="property-item">
                    <label>右文本栏:</label>
                    <input type="text" v-model="footerRightText" placeholder="输入右文本栏内容">
                  </div>
                </div>
                
                <div class="property-group">
                  <h3>缩放设置</h3>
                  <div class="property-item">
                    <label>缩放比例:</label>
                    <input 
                      type="number" 
                      v-model.number="canvasScale"
                      min="0.2"
                      max="2"
                      step="0.1"
                    />
                    <div class="property-note">初始状态：画布宽度自动铺满编辑区，缩放比例 = （编辑区最左侧到右侧滚动条的宽度） / 画布宽度</div>
                  </div>
                  <div class="property-item">
                    <label>缩放操作:</label>
                    <div class="zoom-buttons">
                      <button @click="zoomCanvas(0.1)">放大</button>
                      <button @click="zoomCanvas(-0.1)">缩小</button>
                      <button @click="canvasScale = 0.3">重置</button>
                    </div>
                  </div>
                </div>
                
                <!-- 页面网格设置 -->
                <h3 style="margin-top: 20px;">📐 页面网格</h3>
                <div class="property-group">
                  <!-- 启用网格 -->
                  <div class="property-item">
                    <label>显示网格:</label>
                    <input 
                      type="checkbox" 
                      v-model="layoutGridConfig.enabled"
                    />
                  </div>
                  
                  <!-- 启用吸附 -->
                  <div class="property-item">
                    <label>启用吸附:</label>
                    <input 
                      type="checkbox" 
                      v-model="layoutGridConfig.snapEnabled"
                    />
                  </div>
                  
                  <!-- 网格类型 -->
                  <div class="property-item">
                    <label>网格类型:</label>
                    <select v-model="layoutGridConfig.type">
                      <option value="line">线格网格</option>
                      <option value="dot">点阵网格</option>
                      <option value="horizontal">横线网格</option>
                      <option value="vertical">竖线网格</option>
                    </select>
                  </div>
                  
                  <!-- 网格间距 -->
                  <div class="property-item">
                    <label>网格间距:</label>
                    <input 
                      type="number" 
                      v-model.number="layoutGridConfig.gridSize"
                      min="5"
                      max="200"
                      step="5"
                    />
                    <span>px</span>
                  </div>
                  
                  <!-- 水平偏移 -->
                  <div class="property-item">
                    <label>水平偏移:</label>
                    <input 
                      type="number" 
                      v-model.number="layoutGridConfig.offsetX"
                      min="0"
                      max="500"
                      step="5"
                    />
                    <span>px</span>
                  </div>
                  
                  <!-- 垂直偏移 -->
                  <div class="property-item">
                    <label>垂直偏移:</label>
                    <input 
                      type="number" 
                      v-model.number="layoutGridConfig.offsetY"
                      min="0"
                      max="500"
                      step="5"
                    />
                    <span>px</span>
                  </div>
                  
                  <!-- 吸附模式 -->
                  <div class="property-item">
                    <label>吸附模式:</label>
                    <select v-model="layoutGridConfig.snapMode">
                      <option value="edge">边缘吸附</option>
                      <option value="center">中心吸附</option>
                    </select>
                  </div>
                  
                  <!-- 吸附阈值 -->
                  <div class="property-item">
                    <label>吸附范围:</label>
                    <input 
                      type="number" 
                      v-model.number="layoutGridConfig.snapThreshold"
                      min="1"
                      max="50"
                      step="1"
                    />
                    <span>px</span>
                  </div>
                  
                  <!-- 网格颜色 -->
                  <div class="property-item">
                    <label>网格颜色:</label>
                    <input 
                      type="color" 
                      v-model="layoutGridConfig.gridColor"
                    />
                  </div>
                  
                  <!-- 线粗细 -->
                  <div class="property-item">
                    <label>线粗细:</label>
                    <input 
                      type="number" 
                      v-model.number="layoutGridConfig.gridLineWidth"
                      min="0.5"
                      max="5"
                      step="0.5"
                    />
                    <span>px</span>
                  </div>
                  
                  <!-- 辅助参考线设置 -->
                  <div class="property-item" style="margin-top: 15px; border-top: 1px solid #eee; padding-top: 15px;">
                    <label style="font-weight: bold;">辅助参考线:</label>
                  </div>
                  
                  <!-- 显示参考线 -->
                  <div class="property-item">
                    <label>显示参考线:</label>
                    <input 
                      type="checkbox" 
                      v-model="layoutGridConfig.showGuideLines"
                    />
                  </div>
                  
                  <!-- 显示距离标注 -->
                  <div class="property-item">
                    <label>显示距离标注:</label>
                    <input 
                      type="checkbox" 
                      v-model="layoutGridConfig.showDistanceLabel"
                    />
                  </div>
                  
                  <!-- 参考线颜色 -->
                  <div class="property-item">
                    <label>参考线颜色:</label>
                    <input 
                      type="color" 
                      v-model="layoutGridConfig.guideLineColor"
                    />
                  </div>
                  
                  <!-- 中分线设置 -->
                  <div class="property-item">
                    <label>垂直中分线:</label>
                    <input 
                      type="checkbox" 
                      v-model="layoutGridConfig.showVerticalCenterLine"
                    />
                  </div>
                  <div class="property-item">
                    <label>水平中分线:</label>
                    <input 
                      type="checkbox" 
                      v-model="layoutGridConfig.showHorizontalCenterLine"
                    />
                  </div>
                  
                  <!-- 恢复默认 -->
                  <div class="property-item">
                    <label></label>
                    <button @click="resetLayoutGridConfig" style="padding: 5px 15px; background: #f0f0f0; border: 1px solid #ddd; border-radius: 4px; cursor: pointer;">恢复默认</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- 右侧设计区 -->
        <div class="design-area">
          <div class="ruler-container">
            <!-- 左上角空白区域 -->
            <div class="ruler-corner"></div>
            
            <!-- 水平标尺 -->
            <div class="horizontal-ruler">
              <!-- 刻度线和标签 -->
              <div 
                v-for="tick in horizontalTicks" 
                :key="`h-${tick}`"
                class="horizontal-tick"
                :style="{ left: `${tick}px` }"
              >
                <!-- 刻度线 -->
                <div v-if="tick % 50 !== 0" class="tick-mark"></div>
                <!-- 刻度值 -->
                <div v-if="tick % 50 === 0" class="tick-label">{{ tick }}</div>
              </div>
              <!-- 鼠标指示线 -->
              <div 
                class="ruler-indicator" 
                :style="{ left: `${mousePosition.x}px` }"
              ></div>
            </div>
            
            <!-- 垂直标尺 -->
            <div class="vertical-ruler">
              <div 
                v-for="tick in verticalTicks" 
                :key="`v-${tick}`"
                class="vertical-tick"
                :style="{ top: `${tick}px` }"
              >
                <!-- 刻度值 -->
                <div v-if="tick % 50 === 0" class="tick-label">{{ tick }}</div>
                <!-- 刻度线 -->
                <div v-if="tick % 50 !== 0" class="tick-mark"></div>
              </div>
              <!-- 鼠标指示线 -->
              <div 
                class="ruler-indicator" 
                :style="{ top: `${mousePosition.y}px` }"
              ></div>
            </div>
            
            <!-- 编辑区 -->
            <div class="canvas" ref="canvas" @mousedown="handleCanvasDragStart" @dragover="handleDragOver" @drop="handleDrop" @contextmenu="handleContextMenu" @wheel="handleWheel">
              <!-- 鼠标指示线 -->
              <div 
                class="canvas-indicator horizontal-indicator" 
                :style="{ top: `${mousePosition.y}px` }"
              ></div>
              <div 
                class="canvas-indicator vertical-indicator" 
                :style="{ left: `${mousePosition.x}px` }"
              ></div>
              
              <!-- 选择框（修复版：自动把画布坐标转回屏幕坐标） -->
              <div
                v-if="selectMode && selectionBox.isActive"
                class="selection-box"
                :style="{
                  position: 'absolute',
                  left: `${Math.min(canvasToScreenX(selectionBox.startX), canvasToScreenX(selectionBox.startX + selectionBox.width))}px`,
                  top: `${Math.min(canvasToScreenY(selectionBox.startY), canvasToScreenY(selectionBox.startY + selectionBox.height))}px`,
                  width: `${Math.abs(canvasToScreenX(selectionBox.startX + selectionBox.width) - canvasToScreenX(selectionBox.startX))}px`,
                  height: `${Math.abs(canvasToScreenY(selectionBox.startY + selectionBox.height) - canvasToScreenY(selectionBox.startY))}px`,
                  border: '1px dashed #006400',
                  backgroundColor: 'rgba(0, 100, 0, 0.1)',
                  pointerEvents: 'none',
                  zIndex: 100
                }"
              ></div>
              
              <!-- 画布 -->
              <div class="canvas-area" :style="canvasStyle">
                
                <!-- Logo栏 -->
                <div :style="logoStyle">{{ logoSettings.text }}</div>
                
                <!-- 姓名栏 -->
                <div :style="nameFieldStyle">
                  <span>姓名：__________ 年级：__________</span>
                </div>
                
                <!-- 日期栏 -->
                <div :style="dateFieldStyle">
                  <span>日期：__________ 评分：__________</span>
                </div>
                
                <!-- 页眉 -->
                <div :style="headerStyle"></div>
                
                <!-- 页脚 -->
                <div :style="footerStyle">
                  <span>第 {{ currentPage }} 页</span>
                  <div v-if="footerLeftText" :style="footerLeftTextStyle">{{ footerLeftText }}</div>
                  <div v-if="footerRightText" :style="footerRightTextStyle">{{ footerRightText }}</div>
                </div>
                
                <!-- 内容区 -->
                <div :style="contentAreaStyle"></div>
                
                <!-- 页面布局网格 -->
                <svg 
                  v-if="layoutGridConfig.enabled" 
                  class="layout-grid"
                  :width="canvasSize.width"
                  :height="canvasSize.height"
                  :style="{
                    position: 'absolute',
                    top: 0,
                    left: 0,
                    pointerEvents: 'none',
                    zIndex: 1
                  }"
                >
                  <!-- 线格网格 -->
                  <template v-if="layoutGridConfig.type === 'line'">
                    <!-- 垂直线 -->
                    <line
                      v-for="x in Math.ceil((canvasSize.width - layoutGridConfig.offsetX) / layoutGridConfig.gridSize)"
                      :key="`v-${x}`"
                      :x1="layoutGridConfig.offsetX + (x - 1) * layoutGridConfig.gridSize"
                      :y1="0"
                      :x2="layoutGridConfig.offsetX + (x - 1) * layoutGridConfig.gridSize"
                      :y2="canvasSize.height"
                      :stroke="layoutGridConfig.gridColor"
                      :stroke-width="layoutGridConfig.gridLineWidth"
                    />
                    <!-- 水平线 -->
                    <line
                      v-for="y in Math.ceil((canvasSize.height - layoutGridConfig.offsetY) / layoutGridConfig.gridSize)"
                      :key="`h-${y}`"
                      :x1="0"
                      :y1="layoutGridConfig.offsetY + (y - 1) * layoutGridConfig.gridSize"
                      :x2="canvasSize.width"
                      :y2="layoutGridConfig.offsetY + (y - 1) * layoutGridConfig.gridSize"
                      :stroke="layoutGridConfig.gridColor"
                      :stroke-width="layoutGridConfig.gridLineWidth"
                    />
                  </template>
                  
                  <!-- 点阵网格 -->
                  <template v-if="layoutGridConfig.type === 'dot'">
                    <template
                      v-for="x in Math.ceil((canvasSize.width - layoutGridConfig.offsetX) / layoutGridConfig.gridSize)"
                      :key="`dot-row-${x}`"
                    >
                      <circle
                        v-for="y in Math.ceil((canvasSize.height - layoutGridConfig.offsetY) / layoutGridConfig.gridSize)"
                        :key="`dot-${x}-${y}`"
                        :cx="layoutGridConfig.offsetX + (x - 1) * layoutGridConfig.gridSize"
                        :cy="layoutGridConfig.offsetY + (y - 1) * layoutGridConfig.gridSize"
                        r="1.5"
                        :fill="layoutGridConfig.gridColor"
                      />
                    </template>
                  </template>
                  
                  <!-- 横线网格 -->
                  <template v-if="layoutGridConfig.type === 'horizontal'">
                    <line
                      v-for="y in Math.ceil((canvasSize.height - layoutGridConfig.offsetY) / layoutGridConfig.gridSize)"
                      :key="`h-${y}`"
                      :x1="0"
                      :y1="layoutGridConfig.offsetY + (y - 1) * layoutGridConfig.gridSize"
                      :x2="canvasSize.width"
                      :y2="layoutGridConfig.offsetY + (y - 1) * layoutGridConfig.gridSize"
                      :stroke="layoutGridConfig.gridColor"
                      :stroke-width="layoutGridConfig.gridLineWidth"
                    />
                  </template>
                  
                  <!-- 竖线网格 -->
                  <template v-if="layoutGridConfig.type === 'vertical'">
                    <line
                      v-for="x in Math.ceil((canvasSize.width - layoutGridConfig.offsetX) / layoutGridConfig.gridSize)"
                      :key="`v-${x}`"
                      :x1="layoutGridConfig.offsetX + (x - 1) * layoutGridConfig.gridSize"
                      :y1="0"
                      :x2="layoutGridConfig.offsetX + (x - 1) * layoutGridConfig.gridSize"
                      :y2="canvasSize.height"
                      :stroke="layoutGridConfig.gridColor"
                      :stroke-width="layoutGridConfig.gridLineWidth"
                    />
                  </template>
                  
                  <!-- 垂直中分线 -->
                  <line
                    v-if="layoutGridConfig.showVerticalCenterLine"
                    :x1="canvasSize.width / 2"
                    :y1="0"
                    :x2="canvasSize.width / 2"
                    :y2="canvasSize.height"
                    stroke="#006400"
                    stroke-width="1"
                    stroke-dasharray="5,5"
                  />
                  
                  <!-- 水平中分线 -->
                  <line
                    v-if="layoutGridConfig.showHorizontalCenterLine"
                    :x1="0"
                    :y1="canvasSize.height / 2"
                    :x2="canvasSize.width"
                    :y2="canvasSize.height / 2"
                    stroke="#006400"
                    stroke-width="1"
                    stroke-dasharray="5,5"
                  />
                </svg>
                
                <!-- 磁吸贴靠指示线 -->
                <div 
                  v-if="snapState.isSnapped && dragState.isDragging && dragState.currentElement" 
                  class="snap-indicator"
                >
                  <!-- 水平参考线 -->
                  <div 
                    v-if="snapState.snapAxis === 'vertical'"
                    class="snap-line horizontal-line"
                    :style="{
                      top: `${snapState.snapType === 'top' ? dragState.currentElement.y : 
                             snapState.snapType === 'bottom' ? dragState.currentElement.y + dragState.currentElement.size * 2.5 : 
                             dragState.currentElement.y + (dragState.currentElement.size * 2.5) / 2}px`,
                      left: '0px',
                      width: '100%'
                    }"
                  ></div>
                  
                  <!-- 垂直参考线 -->
                  <div 
                    v-if="snapState.snapAxis === 'horizontal'"
                    class="snap-line vertical-line"
                    :style="{
                      left: `${snapState.snapType === 'left' ? dragState.currentElement.x : 
                             snapState.snapType === 'right' ? dragState.currentElement.x + dragState.currentElement.size * 2.5 : 
                             dragState.currentElement.x + (dragState.currentElement.size * 2.5) / 2}px`,
                      top: '0px',
                      height: '100%'
                    }"
                  ></div>
                </div>
                
                <!-- 辅助参考线（元素对齐） -->
                <svg
                  v-if="guideLinesState.visible && layoutGridConfig.showGuideLines"
                  class="guide-lines"
                  :width="canvasSize.width"
                  :height="canvasSize.height"
                  :style="{
                    position: 'absolute',
                    top: 0,
                    left: 0,
                    pointerEvents: 'none',
                    zIndex: 100
                  }"
                >
                  <!-- 水平参考线 -->
                  <line
                    v-for="(line, index) in guideLinesState.horizontal"
                    :key="`h-guide-${index}`"
                    :x1="line.x1"
                    :y1="line.y"
                    :x2="line.x2"
                    :y2="line.y"
                    :stroke="layoutGridConfig.guideLineColor"
                    stroke-width="1"
                    stroke-dasharray="4,4"
                  />
                  
                  <!-- 垂直参考线 -->
                  <line
                    v-for="(line, index) in guideLinesState.vertical"
                    :key="`v-guide-${index}`"
                    :x1="line.x"
                    :y1="line.y1"
                    :x2="line.x"
                    :y2="line.y2"
                    :stroke="layoutGridConfig.guideLineColor"
                    stroke-width="1"
                    stroke-dasharray="4,4"
                  />
                  
                  <!-- 距离标注 -->
                  <g
                    v-for="(label, index) in guideLinesState.distanceLabels"
                    :key="`label-${index}`"
                    v-if="layoutGridConfig.showDistanceLabel"
                  >
                    <rect
                      :x="label.x - 10"
                      :y="label.y - 24"
                      width="70"
                      height="32"
                      rx="4"
                      fill="rgba(24, 144, 255, 0.9)"
                    />
                    <text
                      :x="label.x + 25"
                      :y="label.y + 2"
                      text-anchor="middle"
                      fill="white"
                      font-size="28"
                      font-weight="bold"
                      font-family="Arial, sans-serif"
                    >{{ label.text }}</text>
                  </g>
                </svg>
                
                <!-- 文字元素 -->
                <template v-for="elementGroup in characters" :key="elementGroup.id">
                  <div
                      v-for="char in elementGroup.chars"
                      :key="char.id"
                      class="character-container"
                      :class="{ 'selected': selectedElement && selectedElement.id === char.id }"
                      :style="getContainerStyle(char)"
                      @click="handleClick(char, $event)"
                      @mousedown="handleMouseDown(char, $event)"
                      @dblclick="handleDoubleClick(char, $event)"
                    >

                    <div class="character-content-wrapper">
                      <!-- 拼音格和笔顺栏容器（描红组件） -->
                      <div v-if="char.componentType === componentTypes.TRACE_CHAR && char.isFirst && (char.showPinyinGrid || char.showStrokeOrder || (char.autoFillPinyin && char.pinyin))" class="trace-header-container" :style="{ width: char.totalWidth + 'px', height: (char.size * 2.5 * 0.4) + 'px', top: '-' + (char.size * 2.5 * 0.4 + 5) + 'px' }">
                        <!-- 拼音格 -->
                        <div v-if="char.showPinyinGrid" class="pinyin-grid-container" :style="{ width: (char.size * 2.5) + 'px', boxSizing: 'border-box' }">
                          <div class="pinyin-grid">
                            <div class="pinyin-text" :style="{ fontSize: (char.size * 2.5 * 0.4 * 0.6) + 'px' }">{{ char.pinyin }}</div>
                            <div class="pinyin-line"></div>
                            <div class="pinyin-line"></div>
                          </div>
                        </div>
                        <!-- 独立拼音显示（描红组件，无拼音格时） -->
                        <div v-else-if="char.autoFillPinyin && char.pinyin" class="pinyin-text-container" :style="{ width: (char.size * 2.5) + 'px', position: 'absolute', left: '0', height: (char.size * 2.5 * 0.4) + 'px', zIndex: '2', pointerEvents: 'none' }">
                          <div class="pinyin-text" :style="{ fontSize: (char.size * 2.5 * 0.4 * 0.6) + 'px' }">{{ char.pinyin }}</div>
                        </div>
                        <!-- 笔顺栏 - 固定在描红字（第二个文字）左侧位置 -->
                        <div v-if="char.showStrokeOrder" class="stroke-order-container" :style="{ position: 'absolute', left: (char.size * 2.5 + 5) + 'px', width: (char.totalWidth - char.size * 2.5 - 5) + 'px' }">
                          <div class="stroke-order-label">笔顺:</div>
                          <div :id="'stroke-' + char.id" class="stroke-order"></div>
                        </div>
                      </div>
                      <!-- 普通拼音格（单字组件） -->
                      <div v-if="char.componentType !== componentTypes.TRACE_CHAR && char.showPinyinGrid" class="pinyin-grid-container" :style="{ width: (char.size * 2.5) + 'px', position: 'absolute', top: '-' + (char.size * 2.5 * 0.4 + 5) + 'px', left: '0', height: (char.size * 2.5 * 0.4) + 'px', zIndex: '2', pointerEvents: 'none', boxSizing: 'border-box' }">
                        <div class="pinyin-grid">
                          <div class="pinyin-text" :style="{ fontSize: (char.size * 2.5 * 0.4 * 0.6) + 'px' }">{{ char.pinyin }}</div>
                          <div class="pinyin-line"></div>
                          <div class="pinyin-line"></div>
                        </div>
                      </div>
                      <!-- 独立拼音显示（单字组件） -->
                      <div v-else-if="char.componentType !== componentTypes.TRACE_CHAR && char.autoFillPinyin && char.pinyin" class="pinyin-text-container" :style="{ width: (char.size * 2.5) + 'px', position: 'absolute', top: '-' + (char.size * 2.5 * 0.4 + 5) + 'px', left: '0', height: (char.size * 2.5 * 0.4) + 'px', zIndex: '2', pointerEvents: 'none' }">
                        <div class="pinyin-text" :style="{ fontSize: (char.size * 2.5 * 0.4 * 0.6) + 'px' }">{{ char.pinyin }}</div>
                      </div>
                      <!-- 辅助格线和文字内容 -->
                      <div class="grid-and-text-container">
                        <!-- 格线容器 -->
                        <div v-if="char.gridType !== '无'" class="grid-container">
                          <div v-if="char.gridType === '方格'">
                            <div class="grid-rect outer-rect"></div>
                          </div>
                          <div v-else-if="char.gridType === '田字格'">
                            <div class="grid-rect outer-rect"></div>
                            <div class="grid-line horizontal-line middle-line"></div>
                            <div class="grid-line vertical-line middle-line"></div>
                          </div>
                          <div v-else-if="char.gridType === '米字格'">
                            <div class="grid-container">
                              <div class="grid-rect outer-rect"></div>
                              <div class="grid-line horizontal-line middle-line"></div>
                              <div class="grid-line vertical-line middle-line"></div>
                              <div class="grid-line diagonal-line-1"></div>
                              <div class="grid-line diagonal-line-2"></div>
                            </div>
                          </div>
                          <div v-else-if="char.gridType === '椭圆米字格'">
                            <div class="grid-rect outer-rect"></div>
                            <div class="grid-line horizontal-line middle-line"></div>
                            <div class="grid-line vertical-line middle-line"></div>
                            <div class="grid-line diagonal-line diagonal-1"></div>
                            <div class="grid-line diagonal-line diagonal-2"></div>
                            <div class="grid-ellipse"></div>
                          </div>
                          <div v-else-if="char.gridType === '回宫格'">
                            <div class="grid-rect outer-rect"></div>
                            <div class="grid-rect inner-rect"></div>
                          </div>
                        </div>
                        <!-- 文字内容 -->
                        <div class="character-content" :style="getCharacterStyle(char)">
                          {{ char.text }}
                        </div>
                      </div>
                    </div>
                  </div>
                </template>
              </div>
              
              <!-- 右键菜单 -->
              <div 
                v-if="contextMenu.visible" 
                class="context-menu"
                :style="{
                  left: `${contextMenu.x}px`,
                  top: `${contextMenu.y}px`
                }"
              >
                <div class="context-menu-item" @click="copyFromContextMenu">
                  复制 (Ctrl+C)
                </div>
                <div class="context-menu-item" @click="pasteFromContextMenu" :disabled="copiedElements.length === 0">
                  粘贴 (Ctrl+V)
                </div>
                <div class="context-menu-item" @click="deleteFromContextMenu" :disabled="!selectedElement && selectedElements.length === 0">
                  删除 (Delete)
                </div>

              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- 我的空间页面 -->
      <div v-show="activePage === 'my-space'" class="my-space-page">
        <div class="my-space-container">
          <h2>我的空间</h2>
          
          <div class="my-space-layout">
            <!-- 左侧竖列菜单 -->
            <div class="my-space-sidebar">
              <div class="sidebar-menu">
                <div 
                  class="menu-item" 
                  :class="{ active: selectedMenuOption === 'info' }"
                  @click="selectedMenuOption = 'info'"
                >
                  我的信息
                </div>
                <div 
                  class="menu-item" 
                  :class="{ active: selectedMenuOption === 'templates' }"
                  @click="selectedMenuOption = 'templates'"
                >
                  我的模板
                </div>
                <div 
                  class="menu-item" 
                  :class="{ active: selectedMenuOption === 'published' }"
                  @click="selectedMenuOption = 'published'"
                >
                  我的发布
                </div>
                <div 
                  class="menu-item" 
                  :class="{ active: selectedMenuOption === 'collections' }"
                  @click="selectedMenuOption = 'collections'"
                >
                  我的收藏
                </div>
              </div>
            </div>
            
            <!-- 右侧显示区域 -->
            <div class="my-space-content">
              <!-- 我的信息板块 -->
              <div v-show="selectedMenuOption === 'info'" class="my-info-section">
                <h3>我的信息</h3>
                <div class="info-form">
                  <div class="info-item">
                    <label>账户:</label>
                    <input type="text" v-model="userInfo.account" placeholder="请输入账户" :disabled="!isEditingInfo" />
                  </div>
                  <div class="info-item">
                    <label>省份:</label>
                    <input type="text" v-model="userInfo.province" placeholder="请输入省份" :disabled="!isEditingInfo" />
                  </div>
                  <div class="info-item">
                    <label>城市:</label>
                    <input type="text" v-model="userInfo.city" placeholder="请输入城市" :disabled="!isEditingInfo" />
                  </div>
                  <div class="info-item">
                    <label>学校:</label>
                    <input type="text" v-model="userInfo.school" placeholder="请输入学校" :disabled="!isEditingInfo" />
                  </div>
                  <div class="info-item">
                    <label>年级:</label>
                    <select v-model="userInfo.grade" class="filter-select" :disabled="!isEditingInfo">
                      <option value="">请选择</option>
                      <option v-for="grade in gradeOptions" :key="grade" :value="grade">{{ grade }}</option>
                    </select>
                  </div>
                  <div class="info-actions">
                    <button v-if="!isEditingInfo" class="edit-info-button" @click="toggleEditInfo">修改信息</button>
                    <div v-else>
                      <button class="save-info-button" @click="saveUserInfo">保存信息</button>
                      <button class="cancel-info-button" @click="toggleEditInfo">取消</button>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- 我的模板板块 -->
              <div v-show="selectedMenuOption === 'templates'" class="my-templates-section">
                <h3>我的模板</h3>
                <div v-if="templates.length === 0" class="no-templates">
                  暂无保存的模板
                </div>
                <div v-else class="templates-grid">
                  <div 
                    v-for="template in templates" 
                    :key="template.id"
                    class="template-item"
                  >
                    <div class="template-thumbnail">
                      <img :src="template.thumbnail" alt="模板预览" />
                      <div v-if="userPublishedTemplates.some(t => t.originalId === template.id)" class="published-badge">已发布</div>
                    </div>
                    <div class="template-info">
                      <h4>{{ template.name }}</h4>
                      <p v-if="template.description">{{ template.description }}</p>
                      <div class="template-meta">
                        <span class="template-date">{{ new Date(template.createdAt).toLocaleString() }}</span>
                      </div>
                      <div class="template-actions">
                        <button @click="loadTemplate(template)" class="template-button load-button">加载</button>
                        <button @click="openPublishDialog(template.id)" class="template-button publish-button">发布</button>
                        <button @click="deleteTemplate(template.id)" class="template-button delete-button">删除</button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- 我的发布板块 -->
              <div v-show="selectedMenuOption === 'published'" class="my-templates-section">
                <h3>我的发布</h3>
                <div v-if="userPublishedTemplates.length === 0" class="no-templates">
                  暂无发布的模板
                </div>
                <div v-else class="templates-grid">
                  <div 
                    v-for="template in userPublishedTemplates" 
                    :key="template.id"
                    class="template-item"
                  >
                    <div class="template-thumbnail">
                      <img :src="template.thumbnail" alt="模板预览" />
                      <div class="published-badge">已发布</div>
                    </div>
                    <div class="template-info">
                      <h4>{{ template.name }}</h4>
                      <p v-if="template.description">{{ template.description }}</p>
                      <div class="template-meta">
                        <span class="template-date">{{ new Date(template.publishDate).toLocaleString() }}</span>
                        <span class="template-stats">浏览: {{ template.views }} | 保存: {{ template.saves }}</span>
                      </div>
                      <div class="template-actions">
                        <button @click="loadTemplate(template)" class="template-button load-button">加载</button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              
              <!-- 我的收藏板块 -->
              <div v-show="selectedMenuOption === 'collections'" class="my-templates-section">
                <h3>我的收藏</h3>
                <div v-if="userCollections.length === 0" class="no-templates">
                  暂无收藏的模板
                </div>
                <div v-else class="templates-grid">
                  <div 
                    v-for="template in userCollections" 
                    :key="template.id"
                    class="template-item"
                  >
                    <div class="template-thumbnail">
                      <img :src="template.thumbnail" alt="模板预览" />
                    </div>
                    <div class="template-info">
                      <h4>{{ template.name }}</h4>
                      <p v-if="template.description">{{ template.description }}</p>
                      <div class="template-meta">
                        <span class="template-author">作者: {{ template.author }}</span>
                        <span class="template-date">{{ new Date(template.publishDate).toLocaleString() }}</span>
                      </div>
                      <div class="template-actions">
                        <button @click="loadTemplate(template)" class="template-button load-button">加载</button>
                        <button @click="saveResourceTemplate(template)" class="template-button save-button">保存</button>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- 资料站页面 -->
      <div v-show="activePage === 'resource-station'" class="resource-station-page">
        <div class="resource-station-container">
          <h2>资料站</h2>
          
          <!-- 搜索和筛选区域 -->
          <div class="resource-station-filters">
            <div class="search-box">
              <input type="text" v-model="searchKeyword" placeholder="搜索模板..." class="search-input" />
              <button class="search-button">搜索</button>
            </div>
            
            <div class="filter-options">
              <div class="filter-item">
                <label>年级:</label>
                <select v-model="filterOptions.grade" class="filter-select">
                  <option value="">全部</option>
                  <option v-for="grade in gradeOptions" :key="grade" :value="grade">{{ grade }}</option>
                </select>
              </div>
              
              <div class="filter-item">
                <label>学科:</label>
                <select v-model="filterOptions.subject" class="filter-select">
                  <option value="">全部</option>
                  <option v-for="subject in subjectOptions" :key="subject" :value="subject">{{ subject }}</option>
                </select>
              </div>
              
              <div class="filter-item">
                <label>省份:</label>
                <select v-model="filterOptions.province" class="filter-select" @change="filterOptions.city = ''">
                  <option value="">全部</option>
                  <option v-for="province in provinceOptions" :key="province" :value="province">{{ province }}</option>
                </select>
              </div>
              
              <div class="filter-item">
                <label>城市:</label>
                <select v-model="filterOptions.city" class="filter-select" :disabled="!filterOptions.province">
                  <option value="">全部</option>
                  <option v-for="city in cityOptions[filterOptions.province] || []" :key="city" :value="city">{{ city }}</option>
                </select>
              </div>
              
              <div class="filter-item">
                <label>类型:</label>
                <select v-model="filterOptions.type" class="filter-select">
                  <option value="">全部</option>
                  <option v-for="type in typeOptions" :key="type" :value="type">{{ type }}</option>
                </select>
              </div>
            </div>
          </div>
          
          <!-- 模板列表 -->
          <div class="resource-station-templates">
            <h3>模板列表</h3>
            <div v-if="filteredAndSearchedTemplates.length === 0" class="no-templates">
              暂无符合条件的模板
            </div>
            <div v-else class="templates-grid">
              <div 
                v-for="template in filteredAndSearchedTemplates" 
                :key="template.id"
                class="template-item"
              >
                <div class="template-thumbnail">
                  <img :src="template.thumbnail" alt="模板预览" />
                </div>
                <div class="template-info">
                  <h4>{{ template.name }}</h4>
                  <p v-if="template.description">{{ template.description }}</p>
                  <div class="template-meta">
                    <span class="template-author">作者: {{ template.author }}</span>
                    <span class="template-date">{{ new Date(template.publishDate).toLocaleString() }}</span>
                    <span class="template-stats">浏览: {{ template.views }} | 保存: {{ template.saves }}</span>
                  </div>
                  <div class="template-actions">
                    <button @click="loadTemplate(template)" class="template-button load-button">预览</button>
                    <button @click="collectTemplate(template)" class="template-button collect-button">收藏</button>
                    <button @click="saveResourceTemplate(template)" class="template-button save-button">保存</button>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
    
    <!-- PDF导出弹窗 -->
    <div v-if="pdfExportDialog.visible" class="pdf-export-dialog-overlay" @click="closePDFExportDialog">
      <div class="pdf-export-dialog" @click.stop>
        <div class="pdf-export-dialog-header">
          <h3>导出PDF</h3>
          <button class="close-btn" @click="closePDFExportDialog">×</button>
        </div>
        
        <div class="pdf-export-dialog-content">
          <!-- 缩略图预览 -->
          <div class="thumbnail-section">
            <label>预览</label>
            <div class="thumbnail-container">
              <img v-if="pdfExportDialog.thumbnail" :src="pdfExportDialog.thumbnail" alt="PDF预览" />
              <div v-else class="thumbnail-loading">生成预览中...</div>
            </div>
          </div>
          
          <!-- 导出设置 -->
          <div class="export-settings">
            <div class="setting-item">
              <label>文件名</label>
              <input 
                type="text" 
                v-model="pdfExportDialog.filename" 
                placeholder="输入文件名"
              />
            </div>
            
            <div class="setting-item">
              <label>图像质量 ({{ pdfExportDialog.quality }}%)</label>
              <input 
                type="range" 
                v-model.number="pdfExportDialog.quality" 
                min="30" 
                max="100" 
                step="5"
              />
              <div class="quality-hint">
                <span>小文件</span>
                <span>高质量</span>
              </div>
            </div>
            
            <div class="setting-item">
              <label>分辨率缩放 ({{ pdfExportDialog.scale }}x)</label>
              <input 
                type="range" 
                v-model.number="pdfExportDialog.scale" 
                min="1" 
                max="4" 
                step="0.5"
              />
              <div class="scale-hint">
                <span>低分辨率</span>
                <span>高分辨率</span>
              </div>
            </div>
            
            <div class="setting-item checkbox-item">
              <label>
                <input type="checkbox" v-model="pdfExportDialog.compress" />
                启用PDF压缩
              </label>
            </div>
          </div>
        </div>
        
        <div class="pdf-export-dialog-footer">
          <button class="btn-cancel" @click="closePDFExportDialog">取消</button>
          <button class="btn-export" @click="confirmExportPDF" :disabled="!pdfExportDialog.thumbnail">
            导出PDF
          </button>
        </div>
      </div>
    </div>

    <!-- 保存模板弹窗 -->
    <div v-if="saveTemplateDialog.visible" class="pdf-export-dialog-overlay" @click="closeSaveTemplateDialog">
      <div class="pdf-export-dialog" @click.stop>
        <div class="pdf-export-dialog-header">
          <h3>保存模板</h3>
          <button class="close-btn" @click="closeSaveTemplateDialog">×</button>
        </div>
        
        <div class="pdf-export-dialog-content">
          <!-- 缩略图预览 -->
          <div class="thumbnail-section">
            <label>预览</label>
            <div class="thumbnail-container">
              <img v-if="saveTemplateDialog.thumbnail" :src="saveTemplateDialog.thumbnail" alt="模板预览" />
              <div v-else class="thumbnail-loading">生成预览中...</div>
            </div>
          </div>
          
          <!-- 保存设置 -->
          <div class="export-settings">
            <div class="setting-item">
              <label>模板名称</label>
              <input 
                type="text" 
                v-model="saveTemplateDialog.filename" 
                placeholder="输入模板名称"
              />
            </div>
            
            <div class="setting-item">
              <label>描述</label>
              <textarea 
                v-model="saveTemplateDialog.description" 
                placeholder="输入模板描述（可选）"
                rows="3"
              ></textarea>
            </div>
          </div>
        </div>
        
        <div class="pdf-export-dialog-footer">
          <button class="btn-cancel" @click="closeSaveTemplateDialog">取消</button>
          <button class="btn-export" @click="saveTemplate" :disabled="!saveTemplateDialog.thumbnail || !saveTemplateDialog.filename.trim()">
            保存模板
          </button>
        </div>
      </div>
    </div>
    
    <!-- 自定义提示框 -->
    <div v-if="notification.visible" class="notification" :class="notification.type">
      <div class="notification-content">
        {{ notification.message }}
      </div>
    </div>
    
    <!-- 确认对话框 -->
    <div v-if="confirmDialog.visible" class="confirm-dialog-overlay" @click="handleCancel">
      <div class="confirm-dialog" @click.stop>
        <div class="confirm-dialog-header">
          <h3>{{ confirmDialog.title }}</h3>
          <button class="close-btn" @click="handleCancel">×</button>
        </div>
        
        <div class="confirm-dialog-content">
          <p>{{ confirmDialog.message }}</p>
        </div>
        
        <div class="confirm-dialog-footer">
          <button class="btn-cancel" @click="handleCancel">{{ confirmDialog.cancelText }}</button>
          <button class="btn-confirm" @click="handleConfirm">{{ confirmDialog.confirmText }}</button>
        </div>
      </div>
    </div>

    <!-- 表情选择栏 -->
    <div v-if="emojiPicker.visible" class="emoji-picker-overlay" @click="closeEmojiPicker">
      <div class="emoji-picker-popup" :style="{ left: emojiPicker.x + 'px', top: emojiPicker.y + 'px' }" @click.stop>
        <h4>选择表情</h4>
        <div class="emoji-grid-popup">
          <span 
            v-for="emoji in emojiCategories[selectedEmojiCategory].emojis" 
            :key="emoji"
            class="emoji-item-popup"
            @click="selectEmoji(emoji)"
          >
            {{ emoji }}
          </span>
        </div>
        <div class="emoji-categories-popup">
          <button 
            v-for="(category, index) in emojiCategories" 
            :key="index"
            class="emoji-category-btn-popup"
            :class="{ active: selectedEmojiCategory === index }"
            @click="selectedEmojiCategory = index"
          >
            {{ category.name }}
          </button>
        </div>
      </div>
    </div>
    
    <!-- 发布模板弹窗 -->
    <div v-if="publishDialog.visible" class="pdf-export-dialog-overlay" @click="closePublishDialog">
      <div class="pdf-export-dialog" @click.stop>
        <div class="pdf-export-dialog-header">
          <h3>发布模板</h3>
          <button class="close-btn" @click="closePublishDialog">×</button>
        </div>
        
        <div class="pdf-export-dialog-content">
          <!-- 发布表单 -->
          <div class="publish-form">
            <div class="publish-form-item">
              <label>年级:</label>
              <select v-model="publishForm.grade" class="publish-form-select">
                <option value="">请选择</option>
                <option v-for="grade in gradeOptions" :key="grade" :value="grade">{{ grade }}</option>
              </select>
            </div>
            
            <div class="publish-form-item">
              <label>学科:</label>
              <select v-model="publishForm.subject" class="publish-form-select">
                <option value="">请选择</option>
                <option v-for="subject in subjectOptions" :key="subject" :value="subject">{{ subject }}</option>
              </select>
            </div>
            
            <div class="publish-form-item">
              <label>省份:</label>
              <select v-model="publishForm.province" class="publish-form-select" @change="publishForm.city = ''">
                <option value="">请选择</option>
                <option v-for="province in provinceOptions" :key="province" :value="province">{{ province }}</option>
              </select>
            </div>
            
            <div class="publish-form-item">
              <label>城市:</label>
              <select v-model="publishForm.city" class="publish-form-select" :disabled="!publishForm.province">
                <option value="">请选择</option>
                <option v-for="city in cityOptions[publishForm.province] || []" :key="city" :value="city">{{ city }}</option>
              </select>
            </div>
            
            <div class="publish-form-item">
              <label>学校:</label>
              <input type="text" v-model="publishForm.school" placeholder="请输入学校" class="publish-form-input" />
            </div>
            
            <div class="publish-form-item">
              <label>类型:</label>
              <select v-model="publishForm.type" class="publish-form-select">
                <option value="">请选择</option>
                <option v-for="type in typeOptions" :key="type" :value="type">{{ type }}</option>
              </select>
            </div>
          </div>
        </div>
        
        <div class="pdf-export-dialog-footer">
          <button class="btn-cancel" @click="closePublishDialog">取消</button>
          <button class="btn-confirm" @click="publishTemplate" :disabled="!publishForm.grade || !publishForm.subject || !publishForm.province || !publishForm.city || !publishForm.type">发布</button>
        </div>
      </div>
    </div>
  </div>
</template>

<style>
/* 全局样式重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 0;
  overflow: hidden;
}
</style>

<style scoped>
/* 批量修改面板 */
.batch-edit-panel {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-radius: 8px;
  padding: 20px;
  margin-bottom: 20px;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}

.batch-edit-info {
  margin-bottom: 15px;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.2);
}

.batch-edit-count {
  font-size: 14px;
  font-weight: bold;
  margin-bottom: 5px;
}

.batch-edit-note {
  font-size: 12px;
  opacity: 0.8;
}

.batch-edit-panel .property-item {
  margin-bottom: 12px;
  display: flex;
  flex-direction: row;
  align-items: center;
  flex-wrap: nowrap;
}

.batch-edit-panel .property-item label {
  width: 100px;
  font-size: 14px;
  color: white;
}

.batch-edit-panel .property-item input,
.batch-edit-panel .property-item select {
  flex: 0 0 auto !important;
  width: 120px !important;
  min-width: 120px !important;
  max-width: 120px !important;
  height: 32px !important;
  padding: 0 8px !important;
  border: 1px solid rgba(255, 255, 255, 0.3) !important;
  border-radius: 4px !important;
  background: rgba(255, 255, 255, 0.1) !important;
  color: white !important;
  font-size: 14px !important;
  box-sizing: border-box !important;
  line-height: 32px !important;
}

/* 优化数值输入框的调节按钮可见性 */
.batch-edit-panel .property-item input[type="number"] {
  text-align: center;
  flex: 0 0 auto !important;
  width: 120px !important;
  min-width: 120px !important;
  max-width: 120px !important;
  height: 32px !important;
  padding: 0 20px 0 8px !important;
  border: 1px solid rgba(255, 255, 255, 0.3) !important;
  border-radius: 4px !important;
  background: rgba(255, 255, 255, 0.1) !important;
  color: white !important;
  font-size: 14px !important;
  box-sizing: border-box !important;
  position: relative !important;
  line-height: 32px !important;
}

/* 强制显示Chrome的调节按钮并设置为白色 */
.batch-edit-panel .property-item input[type="number"]::-webkit-inner-spin-button {
  -webkit-appearance: inner-spin-button !important;
  opacity: 1 !important;
  width: 18px !important;
  height: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  filter: invert(1) brightness(2) !important;
  position: absolute !important;
  right: 0 !important;
  top: 0 !important;
}

/* 隐藏 outer-spin-button，因为 inner-spin-button 已经包含上下箭头 */
.batch-edit-panel .property-item input[type="number"]::-webkit-outer-spin-button {
  -webkit-appearance: none !important;
  display: none !important;
}

/* 悬停效果 */
.batch-edit-panel .property-item input[type="number"]::-webkit-inner-spin-button:hover {
  filter: invert(1) brightness(2.5) !important;
}

.batch-edit-panel .property-item select option {
  background: #764ba2;
  color: white;
  padding: 4px 8px;
}

.batch-edit-panel .property-item select option:hover {
  background: #667eea;
  color: white;
}

.batch-edit-panel .property-item input[type="color"] {
  width: 50px;
  height: 30px;
  padding: 2px;
  border: none;
  cursor: pointer;
}

.batch-edit-panel .property-item input:disabled,
.batch-edit-panel .property-item select:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* 优化批量修改属性面板中勾选框的样式 */
.batch-edit-panel .property-item input[type="checkbox"] {
  width: 18px !important;
  height: 18px !important;
  min-width: 18px !important;
  max-width: 18px !important;
  margin: 0 8px 0 0 !important;
  cursor: pointer;
  accent-color: #667eea;
}

.batch-edit-panel .property-item input[type="checkbox"]:hover {
  opacity: 0.8;
}

.batch-edit-panel .property-item input[type="checkbox"]:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.batch-edit-panel .property-note {
  margin-left: 8px;
  font-size: 11px;
  opacity: 0.8;
  font-style: italic;
  white-space: nowrap;
  flex: 0 0 auto;
}

.batch-edit-panel h3 {
  margin-top: 0;
  margin-bottom: 15px;
  font-size: 18px;
  font-weight: bold;
}

.app-container {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  flex-direction: column;
  background-color: #f5f5f5;
  overflow: hidden;
}

.toolbar {
  height: 56px;
  background: linear-gradient(135deg, #2c3e50 0%, #34495e 100%);
  color: white;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  box-shadow: 0 3px 5px rgba(0, 0, 0, 0.1);
  border-bottom: 2px solid #3498db;
  transition: all 0.3s ease;
}

.toolbar h1 {
  font-size: 20px;
  margin: 0;
  font-weight: 600;
  letter-spacing: 0.5px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
}

.toolbar-buttons {
  display: flex;
  gap: 8px;
  align-items: center;
}

.toolbar-button {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background: #f8f9fa;
  color: #333;
  cursor: pointer;
  font-size: 12px;
  font-weight: 500;
  transition: all 0.2s ease;
  min-width: 80px;
  text-align: center;
}

.toolbar-button:hover {
  background: #e9ecef;
  border-color: #adb5bd;
  transform: translateY(-1px);
}

.toolbar-button:active {
  transform: translateY(0);
}

.toolbar-button:disabled {
  background: #f8f9fa;
  color: #6c757d;
  cursor: not-allowed;
  border-color: #dee2e6;
}

.toolbar-button.active {
  background: #007bff;
  color: white;
  border-color: #007bff;
}

.toolbar-button.active:hover {
  background: #0069d9;
  border-color: #0062cc;
}

.main-content {
  flex: 1;
  display: flex;
  overflow: hidden;
  margin: 0;
  padding: 0;
  width: 100%;
  gap: 0;
}

.design-area {
  flex: 1;
  padding: 0;
  overflow: hidden;
  margin: 0;
  background-color: #f5f5f5;
  display: flex;
  align-items: flex-start;
  justify-content: flex-start;
}

/* 我的空间页面样式 */
.my-space-page {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  background-color: #f5f5f5;
}

.my-space-container {
  max-width: 1200px;
  margin: 0 auto;
}

.my-space-container h2 {
  font-size: 24px;
  margin-bottom: 30px;
  color: #333;
  text-align: center;
}

/* 我的空间布局 */
.my-space-layout {
  display: flex;
  gap: 20px;
  align-items: flex-start;
}

/* 右侧内容区域 */
.my-space-content {
  flex: 1;
  min-width: 0;
}

/* 左侧侧边栏 */
.my-space-sidebar {
  width: 180px;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px 0;
}

/* 侧边栏菜单 */
.sidebar-menu {
  display: flex;
  flex-direction: column;
}

/* 菜单项 */
.menu-item {
  padding: 12px 20px;
  cursor: pointer;
  transition: all 0.2s ease;
  font-size: 14px;
  font-weight: 500;
  color: #666;
  border-left: 3px solid transparent;
}

.menu-item:hover {
  background-color: #f5f5f5;
  color: #333;
}

.menu-item.active {
  background-color: #e8f5e8;
  color: #4CAF50;
  border-left-color: #4CAF50;
}

.my-info-section {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px;
  margin-bottom: 30px;
}

.my-info-section h3 {
  font-size: 18px;
  margin-bottom: 20px;
  color: #555;
  border-bottom: 1px solid #ddd;
  padding-bottom: 10px;
}

.info-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
  margin-bottom: 20px;
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.info-item label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.info-item input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  transition: all 0.3s ease;
}

.info-item input:focus {
  outline: none;
  border-color: #4CAF50;
  box-shadow: 0 0 0 2px rgba(76, 175, 80, 0.1);
}

.info-item input:disabled {
  background-color: #f8f9fa;
  border: 1px solid #e9ecef;
  color: #495057;
  font-weight: 500;
  cursor: default;
}

.info-actions {
  grid-column: 1 / -1;
  display: flex;
  gap: 10px;
  justify-content: flex-start;
  align-items: center;
}

.edit-info-button {
  padding: 10px 20px;
  border: 1px solid #4CAF50;
  border-radius: 4px;
  background-color: white;
  color: #4CAF50;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
}

.edit-info-button:hover {
  background-color: #f0f9f0;
  border-color: #45a049;
}

.save-info-button {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  background-color: #4CAF50;
  color: white;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s ease;
  text-align: center;
}

.save-info-button:hover {
  background-color: #45a049;
}

.cancel-info-button {
  padding: 10px 20px;
  border: 1px solid #ccc;
  border-radius: 4px;
  background-color: white;
  color: #333;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
}

.cancel-info-button:hover {
  background-color: #f5f5f5;
  border-color: #999;
}

/* 资料站页面样式 */
.resource-station-page {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  background-color: #f5f5f5;
}

.resource-station-container {
  max-width: 1200px;
  margin: 0 auto;
}

.resource-station-container h2 {
  font-size: 24px;
  margin-bottom: 30px;
  color: #333;
  text-align: center;
}

/* 搜索和筛选区域 */
.resource-station-filters {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px;
  margin-bottom: 30px;
}

.search-box {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.search-input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

.search-button {
  padding: 8px 20px;
  border: none;
  border-radius: 4px;
  background-color: #4CAF50;
  color: white;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.search-button:hover {
  background-color: #45a049;
}

.filter-options {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 15px;
}

.filter-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.filter-item label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.filter-select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  background-color: white;
  color: #333;
  min-width: 100px;
}

.filter-select option {
  padding: 8px 12px;
  font-size: 14px;
  color: #333;
  background-color: white;
}

.filter-select option:hover {
  background-color: #f0f9f0;
  color: #4CAF50;
}

/* 发布表单中的下拉框 */
.publish-form-select {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  background-color: white;
  color: #333;
  min-width: 100px;
}

.publish-form-select option {
  padding: 8px 12px;
  font-size: 14px;
  color: #333;
  background-color: white;
}

.publish-form-select option:hover {
  background-color: #f0f9f0;
  color: #4CAF50;
}

/* emoji选择器样式 */
.emoji-picker {
  margin-top: 8px;
}

.emoji-grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  padding: 10px;
  background-color: #f9f9f9;
  max-height: 200px;
  overflow-y: auto;
}

.emoji-item {
  font-size: 24px;
  text-align: center;
  cursor: pointer;
  padding: 8px;
  border-radius: 4px;
  transition: all 0.2s ease;
}

.emoji-item:hover {
  background-color: #e8f5e8;
  transform: scale(1.1);
}

/* emoji分类标签样式 */
.emoji-categories {
  display: flex;
  gap: 8px;
  margin-bottom: 10px;
  flex-wrap: wrap;
}

.emoji-category-btn {
  padding: 6px 12px;
  border: 1px solid #ddd;
  border-radius: 16px;
  background-color: white;
  color: #333;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.emoji-category-btn:hover {
  background-color: #f0f9f0;
  border-color: #4CAF50;
}

.emoji-category-btn.active {
  background-color: #4CAF50;
  color: white;
  border-color: #4CAF50;
}

/* 资料站模板列表 */
.resource-station-templates {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px;
  margin-bottom: 30px;
}

.resource-station-templates h3 {
  font-size: 18px;
  margin-bottom: 20px;
  color: #555;
  border-bottom: 1px solid #ddd;
  padding-bottom: 10px;
}

/* 发布表单样式 */
.publish-form {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 15px;
}

.publish-form-item {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.publish-form-item label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.publish-form-select,
.publish-form-input {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

/* 模板卡片样式扩展 */
.template-thumbnail {
  position: relative;
  width: 100%;
  height: 180px;
  overflow: hidden;
  background-color: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.published-badge {
  position: absolute;
  top: 10px;
  right: 10px;
  background-color: #4CAF50;
  color: white;
  padding: 4px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
}

.template-author {
  display: block;
  margin-bottom: 5px;
  font-size: 13px;
  color: #666;
}

.template-stats {
  display: block;
  margin-top: 5px;
  font-size: 12px;
  color: #999;
}

/* 按钮样式扩展 */
.publish-button {
  background-color: #2196F3;
  color: white;
}

.publish-button:hover {
  background-color: #0b7dda;
}

.collect-button {
  background-color: #ff9800;
  color: white;
}

.collect-button:hover {
  background-color: #e68a00;
}

.save-button {
  background-color: #9c27b0;
  color: white;
}

.save-button:hover {
  background-color: #7b1fa2;
}

.my-templates-section {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
  padding: 20px;
  margin-bottom: 30px;
}

.my-templates-section h3 {
  font-size: 18px;
  margin-bottom: 20px;
  color: #555;
  border-bottom: 1px solid #ddd;
  padding-bottom: 10px;
}

.no-templates {
  text-align: center;
  padding: 60px 20px;
  color: #999;
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.templates-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 20px;
}

.template-item {
  background-color: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  overflow: hidden;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.template-item:hover {
  transform: translateY(-5px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
}

.template-thumbnail {
  width: 100%;
  height: 180px;
  overflow: hidden;
  background-color: #f0f0f0;
  display: flex;
  align-items: center;
  justify-content: center;
}

.template-thumbnail img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
  transition: transform 0.3s ease;
}

.template-item:hover .template-thumbnail img {
  transform: scale(1.05);
}

.template-info {
  padding: 15px;
}

.template-info h4 {
  font-size: 16px;
  margin-bottom: 8px;
  color: #333;
}

.template-info p {
  font-size: 14px;
  margin-bottom: 10px;
  color: #666;
  line-height: 1.4;
}

.template-meta {
  font-size: 12px;
  color: #999;
  margin-bottom: 15px;
}

.template-actions {
  display: flex;
  gap: 10px;
}

.template-button {
  flex: 1;
  padding: 8px 12px;
  border: none;
  border-radius: 4px;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.load-button {
  background-color: #4CAF50;
  color: white;
}

.load-button:hover {
  background-color: #45a049;
}

.delete-button {
  background-color: #f44336;
  color: white;
}

.delete-button:hover {
  background-color: #da190b;
}

.ruler-container {
  position: relative;
  width: 100%;
  height: 100%;
  margin: 0;
  min-width: 1200px;
  min-height: 900px;
}

.ruler-container .horizontal-ruler {
  position: absolute;
  top: 0;
  left: 20px;
}

.ruler-container .vertical-ruler {
  position: absolute;
  top: 20px;
  left: 0;
}

.ruler-corner {
  position: absolute;
  top: 0;
  left: 0;
  width: 20px;
  height: 20px;
  background-color: #ddd;
  border: 1px solid #ccc;
  border-bottom: none;
  border-right: none;
  z-index: 10;
}

.horizontal-ruler {
  position: relative;
  top: 0;
  left: 20px;
  height: 20px;
  width: calc(100% - 20px);
  border-top: none;
  border-left: none;
  border-right: 1px solid #ccc;
  border-bottom: 1px solid #ccc;
  z-index: 5;
  background-color: #f0f0f0;
}

.vertical-ruler {
  position: relative;
  top: 20px;
  left: 0;
  width: 20px;
  height: calc(100% - 20px);
  border-left: none;
  border-top: none;
  border-right: 1px solid #ccc;
  border-bottom: 1px solid #ccc;
  z-index: 5;
  background-color: #f0f0f0;
}

/* 右键菜单样式 */
.context-menu-separator {
  height: 1px;
  background-color: #e0e0e0;
  margin: 4px 0;
}

.canvas {
  position: absolute;
  top: 20px;
  left: 20px;
  width: calc(100% - 20px);
  height: calc(100% - 20px);
  background-color: #333;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
  border: 1px solid #555;
  z-index: 1;
  overflow: auto;
}

.canvas-area {
  position: relative;
  margin: 0 auto;
  z-index: 2;
}

.horizontal-tick {
  position: absolute;
  top: 0;
  left: 0;
  width: 20px;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  transform: translateX(-10px);
}

.vertical-tick {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 20px;
  display: flex;
  flex-direction: row;
  align-items: flex-end;
  justify-content: flex-end;
  transform: translateY(-20px);
}

/* 重置所有刻度线样式 */
.tick-mark {
  background-color: #666 !important;
  border: none !important;
  outline: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

/* 水平刻度线样式 */
.horizontal-ruler .horizontal-tick .tick-mark {
  width: 0.5px !important;
  height: 6px !important;
  background-color: #666 !important;
  margin-top: auto !important;
  border: none !important;
  outline: none !important;
  box-shadow: none !important;
}

/* 垂直刻度线样式 */
.vertical-ruler .vertical-tick .tick-mark {
  width: 6px !important;
  height: 0.5px !important;
  background-color: #666 !important;
  margin-left: auto !important;
  margin-top: auto !important;
  border: none !important;
  outline: none !important;
  box-shadow: none !important;
  display: block !important;
}

/* .vertical-tick .tick-mark.major-tick {
  width: 5px;
  height: 2px;
  margin-left: 3px;
} */

.tick-label {
  font-size: 8px;
  color: #666;
  text-align: center;
}

.horizontal-tick .tick-label {
  font-size: 8px;
  color: #333;
  text-align: center;
  width: 20px;
  position: absolute;
  top: 2px;
  text-align: center;
}

.vertical-tick .tick-label {
  font-size: 8px;
  color: #333;
  text-align: right;
  position: absolute;
  top: 6px;
  right: 5px;
  width: 20px;
  text-align: right;
  padding: 1px 0;
  z-index: 1;
}

.ruler-indicator {
  position: absolute;
  background-color: #ff0000;
  z-index: 10;
}

.horizontal-ruler .ruler-indicator {
  width: 1px;
  height: 100%;
}

.vertical-ruler .ruler-indicator {
  width: 100%;
  height: 1px;
}

.canvas-indicator {
  position: absolute;
  background-color: rgba(255, 0, 0, 0.3);
  z-index: 5;
  pointer-events: none;
}

.horizontal-indicator {
  width: 100%;
  height: 1px;
}

.vertical-indicator {
  width: 1px;
  height: 100%;
}

.left-panel-container {
  width: 320px;
  display: flex;
  flex-direction: column;
  height: 100%;
  border-right: 1px solid #ddd;
}

.component-library-panel {
  background-color: white;
  padding: 20px;
  border-bottom: 1px solid #ddd;
  max-height: 200px;
  overflow-y: auto;
}

.component-library-panel h3,
.property-panel h3 {
  font-size: 14px;
  margin-top: 0;
  margin-bottom: 8px;
  font-weight: 600;
  color: #333;
  line-height: 1.2;
}

/* 元件列表网格布局 */
.component-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

/* Tab容器样式 */
.tab-container {
  display: flex;
  margin-bottom: 10px;
  border-bottom: 1px solid #e0e0e0;
  border-radius: 6px 6px 0 0;
  overflow: hidden;
}

/* Tab项样式 */
.tab-item {
  padding: 6px 12px;
  cursor: pointer;
  border-bottom: 2px solid transparent;
  transition: all 0.3s ease;
  font-size: 12px;
  font-weight: 500;
  border-radius: 6px 6px 0 0;
}

.tab-item:hover {
  background-color: #f5f5f5;
}

.tab-item.active {
  border-bottom-color: #4CAF50;
  background-color: #ffffff;
  font-weight: 600;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.05);
}

/* Tab内容样式 */
.tab-content {
  padding: 10px 0;
}

.component-list {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
  margin-top: 15px;
}

.component-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 10px 8px 8px;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  background-color: #f9f9f9;
  height: 90px;
  text-align: center;
  justify-content: flex-start;
  position: relative;
}

.component-item:hover {
  background-color: #f0f8ff;
  border-color: #3498db;
  transform: translateY(-1px);
  box-shadow: 0 2px 4px rgba(52, 152, 219, 0.2);
}

.component-icon {
  font-size: 26px;
  margin-bottom: 2px;
  width: 50px;
  height: 50px;
  aspect-ratio: 1 / 1;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid #006400;
  position: relative;
  background-color: white;
  border-radius: 4px;
  flex-shrink: 0;
  z-index: 1;
}

.component-icon::before,
.component-icon::after {
  content: '';
  position: absolute;
  background-color: #006400;
  z-index: -1;
}

.component-icon::before {
  width: 100%;
  height: 1px;
  top: 50%;
  transform: translateY(-50%);
}

.component-icon::after {
  width: 1px;
  height: 100%;
  left: 50%;
  transform: translateX(-50%);
}

.component-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: flex-start;
  width: 100%;
}

.component-name {
  font-weight: 700;
  font-size: 12px;
  color: #333;
  text-align: center;
  width: 100%;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.component-description {
  font-size: 12px;
  color: #666;
  line-height: 1.3;
}

.property-panel {
  background-color: white;
  padding: 20px;
  overflow-y: auto;
  flex: 1;
  border-top: none;
  border-bottom: none;
}

.property-panel h3 {
  font-size: 14px;
  margin-top: 0;
  margin-bottom: 8px;
  font-weight: 600;
  color: #333;
  line-height: 1.2;
}

.property-group {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.property-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: space-between;
  gap: 10px;
  margin-bottom: 8px;
  flex-wrap: wrap;
}

.property-item .property-note {
  width: 100%;
  margin-top: 4px;
  margin-left: 0;
  padding-left: 110px; /* 使用padding替代margin，确保文字正确对齐 */
  box-sizing: border-box;
}

.property-item.batch-input-container {
  flex-direction: column;
  align-items: flex-start;
  gap: 8px;
}

.property-item.batch-input-container .batch-input-wrapper {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 3.92px;
}

.property-item.batch-input-container textarea {
  width: 100%;
  box-sizing: border-box;
}

.property-item.batch-input-container .batch-input-button {
  align-self: center;
  margin-top: 3.92px;
  padding: 2.94px 5.88px;
  background-color: #3498db;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s ease;
}

.property-item.batch-input-container .batch-input-button:hover {
  background-color: #2980b9;
}

.property-item label {
  font-size: 14px;
  color: #666;
  text-align: left;
  min-width: 100px;
  flex-shrink: 0;
}

.property-item input[type="text"],
.property-item input[type="number"],
.property-item select {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  width: 150px;
  min-width: 150px;
  max-width: 150px;
  text-align: left;
  box-sizing: border-box;
}

.property-item input[type="checkbox"] {
  width: auto;
  margin: 0;
  flex-shrink: 0;
  text-align: left;
}

.batch-input-textarea {
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  resize: vertical;
  min-height: 72px; /* 普通输入框高度的三倍 */
  font-family: inherit;
}

.batch-input-button {
  margin-top: 5.6px;
  padding: 4.2px 8.4px;
  border: none;
  border-radius: 4px;
  background-color: #3498db;
  color: white;
  cursor: pointer;
  font-size: 12px;
  transition: background-color 0.3s ease;
}

.batch-input-button:hover {
  background-color: #2980b9;
}

.zoom-buttons {
  display: flex;
  gap: 5px;
  margin-top: 5px;
}

.zoom-buttons button {
  padding: 5px 10px;
  border: none;
  border-radius: 4px;
  background-color: #3498db;
  color: white;
  cursor: pointer;
  font-size: 12px;
  transition: background-color 0.3s ease;
}

.zoom-buttons button:hover {
  background-color: #2980b9;
}

.property-note {
  font-size: 12px;
  color: #666;
  margin-top: 4px;
  line-height: 1.3;
  font-style: italic;
}

.no-selection {
  color: #999;
  font-style: italic;
  margin-top: 20px;
}

/* 自定义通知框样式 */
.notification {
  position: fixed;
  top: 20px;
  right: 20px;
  padding: 16px 20px;
  border-radius: 8px;
  color: white;
  font-size: 14px;
  font-weight: 500;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  z-index: 1000;
  animation: slideIn 0.3s ease-out;
  max-width: 300px;
  word-wrap: break-word;
}

.notification.success {
  background-color: #4CAF50;
}

.notification.error {
  background-color: #f44336;
}

.notification.info {
  background-color: #2196F3;
}

.notification-content {
  display: flex;
  align-items: center;
  justify-content: center;
}

@keyframes slideIn {
  from {
    transform: translateX(100%);
    opacity: 0;
  }
  to {
    transform: translateX(0);
    opacity: 1;
  }
}

/* 确认对话框样式 */
.confirm-dialog-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 9999;
}

.confirm-dialog {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  width: 400px;
  max-width: 90%;
  overflow: hidden;
  animation: fadeIn 0.3s ease-out;
}

.confirm-dialog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #e0e0e0;
  background-color: #f5f5f5;
}

.confirm-dialog-header h3 {
  margin: 0;
  font-size: 16px;
  font-weight: 600;
  color: #333;
}

.confirm-dialog-content {
  padding: 24px 20px;
  text-align: center;
}

.confirm-dialog-content p {
  margin: 0;
  font-size: 14px;
  color: #666;
  line-height: 1.5;
}

.confirm-dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  padding: 16px 20px;
  border-top: 1px solid #e0e0e0;
  background-color: #f5f5f5;
}

.btn-cancel {
  padding: 8px 16px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: white;
  color: #333;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s ease;
}

.btn-cancel:hover {
  background-color: #f5f5f5;
  border-color: #adb5bd;
}

.btn-confirm {
  padding: 8px 16px;
  border: 1px solid #f44336;
  border-radius: 4px;
  background-color: #f44336;
  color: white;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s ease;
}

.btn-confirm:hover {
  background-color: #da190b;
  border-color: #c62828;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* 表情选择栏样式 */
.emoji-picker-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  z-index: 9999;
}

.emoji-picker-popup {
  position: absolute;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 8px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
  padding: 15px;
  z-index: 10000;
  min-width: 300px;
}

.emoji-picker-popup h4 {
  margin-top: 0;
  margin-bottom: 10px;
  font-size: 14px;
  color: #333;
}

.emoji-grid-popup {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 8px;
  margin-bottom: 10px;
  max-height: 200px;
  overflow-y: auto;
}

.emoji-item-popup {
  font-size: 20px;
  text-align: center;
  cursor: pointer;
  padding: 8px;
  border-radius: 4px;
  transition: all 0.2s ease;
}

.emoji-item-popup:hover {
  background-color: #f0f9f0;
  transform: scale(1.1);
}

.emoji-categories-popup {
  display: flex;
  gap: 8px;
  margin-top: 10px;
  flex-wrap: wrap;
}

.emoji-category-btn-popup {
  padding: 6px 12px;
  border: 1px solid #ddd;
  border-radius: 16px;
  background-color: white;
  color: #333;
  font-size: 12px;
  cursor: pointer;
  transition: all 0.2s ease;
}

.emoji-category-btn-popup:hover {
  background-color: #f0f9f0;
  border-color: #4CAF50;
}

.emoji-category-btn-popup.active {
  background-color: #4CAF50;
  color: white;
  border-color: #4CAF50;
}



/* 辅助格线样式 */
.character-container {
  position: relative;
}

.grid-container {
  position: relative;
  width: 100%;
  height: 100%;
  pointer-events: none;
  display: flex;
  align-items: center;
  justify-content: center;
}

.grid-line {
  position: absolute;
  background-color: #006400;
  opacity: 0.9;
}

.horizontal-line {
  width: 100%;
  height: 1px;
}

.vertical-line {
  width: 1px;
  height: 100%;
}

.middle-line {
  top: 0;
  left: 50%;
  transform: translateX(-50%);
}

.horizontal-line.middle-line {
  top: 50%;
  left: 0;
  transform: translateY(-50%);
}

.vertical-line.middle-line {
  top: 0;
  left: 50%;
  transform: translateX(-50%);
}

/* 米字格对角线样式 */
.diagonal-line-1 {
  position: absolute;
  width: 141.4%;
  height: 1px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(45deg);
  background-color: #006400;
  opacity: 0.9;
}

.diagonal-line-2 {
  position: absolute;
  width: 141.4%;
  height: 1px;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%) rotate(-45deg);
  background-color: #006400;
  opacity: 0.9;
}

.top-line {
  top: 20%;
  left: 0;
}

.bottom-line {
  bottom: 20%;
  left: 0;
}

.left-line {
  left: 20%;
  top: 0;
}

.right-line {
  right: 20%;
  top: 0;
}

.diagonal-1 {
  transform: rotate(45deg);
}

.diagonal-2 {
  transform: rotate(-45deg);
}

.grid-rect {
  position: absolute;
  border: 1px solid #006400;
  opacity: 0.9;
}

.inner-rect {
  top: 30%;
  left: 30%;
  width: 40%;
  height: 40%;
}

.outer-rect {
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-width: 2px;
}

.grid-ellipse {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 80%;
  height: 100%;
  border: 1px solid #006400;
  border-radius: 50%;
  transform: translate(-50%, -50%);
  opacity: 0.9;
}

/* 描红组件头部容器 */
.trace-header-container {
  position: absolute;
  top: -40px;
  left: 0;
  height: 32px;
  z-index: 2;
  pointer-events: none;
  display: flex;
  align-items: center;
  background-color: rgba(255, 255, 255, 0.9);
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

/* 拼音格样式 */
.pinyin-grid-container {
  height: 100%;
  display: flex;
  align-items: center;
  background-color: rgba(255, 255, 255, 0.9);
  box-sizing: border-box;
  padding: 0;
  margin: 0;
}

.pinyin-grid {
  width: 100%;
  height: 100%;
  border: 1px solid #006400;
  opacity: 0.9;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
}

.stroke-order-container {
  margin-left: 5px;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  gap: 1px;
}

.stroke-order {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: flex-start;
  box-sizing: border-box;
  padding: 0 2px;
}

.stroke-order-label {
  font-size: 45px;
  font-family: Arial, sans-serif;
  color: white;
  background-color: #006400;
  border-radius: 4px;
  padding: 8px 8px;
  margin-right: 5px;
  white-space: nowrap;
  display: flex;
  align-items: center;
  flex-shrink: 0;
  line-height: 1;
}

.pinyin-text {
  font-size: 14px;
  font-family: Arial, sans-serif;
  text-align: center;
  z-index: 1;
  color: rgba(255, 0, 0, 0.8);
  line-height: 1;
  padding: 0 5px;
}

/* 拼音格内的拼音文本 */
.pinyin-grid .pinyin-text {
  position: absolute;
}

.pinyin-line {
  position: absolute;
  width: 100%;
  height: 1px;
  background-color: #006400;
  opacity: 0.9;
  box-sizing: border-box;
  z-index: 0;
}

.pinyin-grid .pinyin-line:nth-child(2) {
  top: 33.33%;
}

.pinyin-grid .pinyin-line:nth-child(3) {
  top: 66.67%;
}

/* 当没有拼音文本时的线条位置 */
.pinyin-grid:not(:has(.pinyin-text)) .pinyin-line:nth-child(1) {
  top: 33.33%;
}

.pinyin-grid:not(:has(.pinyin-text)) .pinyin-line:nth-child(2) {
  top: 66.67%;
}

/* 无拼音格时的拼音文本容器 */
.pinyin-text-container {
  position: absolute;
  left: 0;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  z-index: 2;
  pointer-events: none;
  justify-content: center;
}

.character-content-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.grid-and-text-container {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.grid-container {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  display: flex;
  align-items: center;
  justify-content: center;
}

.character-content {
  position: relative;
  z-index: 1;
  text-align: center;
  font-weight: 600;
}

/* 磁吸贴靠指示线样式 */
.snap-indicator {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 10;
}

.snap-line {
  position: absolute;
  background-color: #00ff00;
  opacity: 0.8;
  pointer-events: none;
}

.snap-line.horizontal-line {
  height: 1px;
  background-image: repeating-linear-gradient(90deg, #00ff00, #00ff00 5px, transparent 5px, transparent 10px);
}

.snap-line.vertical-line {
  width: 1px;
  background-image: repeating-linear-gradient(0deg, #00ff00, #00ff00 5px, transparent 5px, transparent 10px);
}

/* 选择框样式 */
.selection-box {
  position: absolute;
  border: 1px dashed #006400;
  background-color: rgba(0, 100, 0, 0.1);
  pointer-events: none;
  z-index: 100;
}

/* 右键菜单样式 */
.context-menu {
  position: fixed;
  background-color: white;
  border: 1px solid #ddd;
  border-radius: 6px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  z-index: 1000;
  min-width: 120px;
  overflow: hidden;
}

.context-menu-item {
  padding: 8px 12px;
  cursor: pointer;
  transition: background-color 0.3s ease;
  font-size: 14px;
}

.context-menu-item:hover {
  background-color: #f5f5f5;
}

.context-menu-item:disabled {
  color: #ccc;
  cursor: not-allowed;
}

.context-menu-item:disabled:hover {
  background-color: transparent;
}

/* PDF导出弹窗样式 */
.pdf-export-dialog-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.pdf-export-dialog {
  background-color: white;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.15);
  width: 500px;
  max-width: 90vw;
  max-height: 90vh;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.pdf-export-dialog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 20px;
  border-bottom: 1px solid #e0e0e0;
  background-color: #f8f9fa;
}

.pdf-export-dialog-header h3 {
  margin: 0;
  font-size: 18px;
  font-weight: 600;
  color: #333;
}

.pdf-export-dialog-header .close-btn {
  background: none;
  border: none;
  font-size: 24px;
  color: #666;
  cursor: pointer;
  padding: 0;
  width: 32px;
  height: 32px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 4px;
  transition: background-color 0.2s;
}

.pdf-export-dialog-header .close-btn:hover {
  background-color: #e0e0e0;
}

.pdf-export-dialog-content {
  padding: 20px;
  overflow-y: auto;
  flex: 1;
}

.thumbnail-section {
  margin-bottom: 20px;
}

.thumbnail-section label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  color: #333;
  margin-bottom: 8px;
}

.thumbnail-container {
  width: 100%;
  height: 200px;
  border: 1px solid #ddd;
  border-radius: 6px;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: #f5f5f5;
}

.thumbnail-container img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.thumbnail-loading {
  color: #666;
  font-size: 14px;
}

.export-settings {
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.setting-item {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.setting-item label {
  font-size: 14px;
  font-weight: 500;
  color: #333;
}

.setting-item input[type="text"] {
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
  width: 100%;
  box-sizing: border-box;
}

.setting-item input[type="range"] {
  width: 100%;
  cursor: pointer;
}

.quality-hint,
.scale-hint {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: #666;
}

.checkbox-item label {
  display: flex;
  align-items: center;
  gap: 8px;
  cursor: pointer;
}

.checkbox-item input[type="checkbox"] {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.pdf-export-dialog-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 16px 20px;
  border-top: 1px solid #e0e0e0;
  background-color: #f8f9fa;
}

.pdf-export-dialog-footer button {
  padding: 8px 20px;
  border-radius: 4px;
  font-size: 14px;
  cursor: pointer;
  transition: all 0.2s;
}

.btn-cancel {
  background-color: white;
  border: 1px solid #ddd;
  color: #333;
}

.btn-cancel:hover {
  background-color: #f5f5f5;
}

.btn-export {
  background-color: #3498db;
  border: 1px solid #3498db;
  color: white;
}

.btn-export:hover {
  background-color: #2980b9;
  border-color: #2980b9;
}

.btn-export:disabled {
  background-color: #bdc3c7;
  border-color: #bdc3c7;
  cursor: not-allowed;
}
</style>
