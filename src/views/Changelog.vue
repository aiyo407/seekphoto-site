<template>
  <div class="changelog-page">
    <!-- Page Hero -->
    <section class="page-hero">
      <div class="container">
        <h1>{{ c.changelog.heroTitle }}</h1>
        <p>{{ c.changelog.heroDesc }}</p>
      </div>
    </section>

    <!-- 版本列表 -->
    <section class="versions">
      <div class="container">
        <div class="timeline">
          <div class="version-item" v-for="item in versions" :key="item.version">
            <div class="version-dot" :class="item.tagType"></div>
            <div class="version-card">
              <div class="version-header">
                <div class="version-title">
                  <h3>{{ item.version }}</h3>
                  <span class="version-tag" :class="item.tagType">{{ tagLabels[item.tag] }}</span>
                </div>
                <span class="version-date">{{ item.date }}</span>
              </div>
              <ul class="version-changes">
                <li v-for="change in item.changes" :key="change">{{ change }}</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="cta">
      <div class="container">
        <div class="cta-card">
          <h2>{{ c.changelog.ctaTitle }}</h2>
          <p>{{ c.changelog.ctaDesc.replace('{v}', APP_VERSION_DISPLAY) }}</p>
          <router-link :to="loc('/download')" class="btn btn-primary btn-large">
            {{ c.common.download }}
          </router-link>
          <span class="cta-note">{{ c.common.supportWin }}</span>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { APP_VERSION_DISPLAY } from '../config/version'
import { localeFromPath, localizedPath } from '../locales'
import { useSiteContent } from '../composables/useSiteContent'

const c = useSiteContent()
const route = useRoute()
// computed：组件创建早于路由首次解析，一次性求值会把语言冻结在 '/'（=简体）→ 链接丢前缀
const currentLocale = computed(() => localeFromPath(route.path))
const loc = (b: string) => localizedPath(b, currentLocale.value)
const tagLabels = computed(() => c.value.changelog.tags as unknown as Record<string, string>)

interface Version {
  version: string
  date: string
  tag: string
  tagType: 'latest' | 'feature' | 'initial'
  changes: string[]
}

const versions: Version[] = [
  {
    version: 'v0.14.13',
    date: '2026-12-26',
    tag: '新功能',
    tagType: 'latest',
    changes: [
      '新增「时光回忆」：把往年今日与往年本周的照片按年份聚成回忆卡片，点开即可逐张沉浸重温，显示拍摄日期与地点，支持自动轮播与键盘切换',
      '瀑布流、列表与网格视图改版，缩略图缩放滑杆悬浮右侧并自动收起，顶栏图标合并为单一菜单，浏览更顺手',
      '修复「往年本周」回忆长期空白的问题，并统一了批量评分、标签与智能选片等弹窗的视觉风格',
    ],
  },
  {
    version: 'v0.14.12',
    date: '2026-12-24',
    tag: '体验优化',
    tagType: 'feature',
    changes: [
      '搜索优先：搜索照片时后台缩略图回填立即让出资源，搜索响应更快更跟手，结束后自动恢复',
      '索引进度与控制统一收进底部活动中心，顶栏只保留照片库统计，界面更清爽',
    ],
  },
  {
    version: 'v0.14.11',
    date: '2026-12-23',
    tag: '关键修复',
    tagType: 'feature',
    changes: [
      '语义搜索结果更精准：搜索「老人」等具体关键词不再几乎全库命中，相关结果大幅收敛，前排排序保持不变',
      '相似度显示回归真实余弦值（0~100%），侧栏「相似度」滑块恢复直觉',
      '已付款订单重复获取激活码不再报错，可凭订单号按当前设备重新找回，激活成功页配色统一为品牌紫色',
    ],
  },
  {
    version: 'v0.14.10',
    date: '2026-12-22',
    tag: '体验优化',
    tagType: 'feature',
    changes: [
      '添加大容量照片目录或整个盘符时，确认弹窗立即出现，不再先花数十秒扫描统计照片数量',
      '照片数量与预计耗时改由扫描过程实时展示，随时可暂停，不必在添加前干等',
      '扫描进行中继续添加目录会自动排队，当前任务结束后接着扫描',
    ],
  },
  {
    version: 'v0.14.9',
    date: '2026-12-20',
    tag: '体验优化',
    tagType: 'feature',
    changes: [
      '界面专业度全面升级：顶栏、侧栏、看图与设置逐处打磨',
      '大图看图可常驻照片属性栏，拍摄时间、地点、相机、规格、文件夹等信息一目了然，可用工具栏按钮或 I 键收起',
      '筛选维度显示实时照片数量，数字稳定不再跳变；点年份展开月份并筛选整年，再点一次收起',
      '搜索无结果页重新设计，给出清晰示例引导；筛选无匹配可一键重置',
      '设置页视觉统一：图片来源改为卡片式布局，激活管理与隐私页色调统一为品牌色',
      '修复更新时间显示为 UTC、AI 引擎下载被代理拦截失败、不装模型看不到照片、筛选结果不显示、勾选框被日期遮挡等问题',
    ],
  },
  {
    version: 'v0.14.8',
    date: '2026-12-20',
    tag: '关键修复',
    tagType: 'feature',
    changes: [
      '修复清空索引时长时间无响应的问题，大批量照片也能快速完成',
      '清空索引后同步清理照片文字、标签与 AI 标签记录，重启后标签不会重新出现',
      '修复清空后来源状态与缩略图进度不一致的问题，不再出现「0 张已收录」却显示待生成数万张预览的矛盾数据',
      '修复删除标签后重启复活的问题',
      '修复活动中心在图片缓存清空后显示假进度的问题',
    ],
  },
  {
    version: 'v0.14.7',
    date: '2026-12-15',
    tag: '功能更新',
    tagType: 'feature',
    changes: [
      '付款后自动激活：在官网购买专业版后回到应用即可自动完成激活，无需手动抄写订单号或激活码；等待期间显示进度，可随时取消',
      '断点续传：付款等待期间关闭窗口，下次打开会从断点继续，不用重复下单',
      '激活引导更清晰：等待付款时给出明确提示，手动激活后自动停止后台等待，避免重复发码',
      '修复点击「升级专业版」按钮后界面短暂卡住的问题，购买入口即点即响应',
    ],
  },
  {
    version: 'v0.14.6',
    date: '2026-12-07',
    tag: '体验优化',
    tagType: 'feature',
    changes: [
      '界面细节打磨：侧栏与网格间距调整、照片卡片改为 4:3、信息面板默认收起并记住开关、主网格首次占满宽度；窄窗口顶栏不再被裁切',
      '侧栏宽度可记忆：调整后自动保存，下次打开保持上次的布局',
      '删除与整理更可靠：相似照片组删除前补充逐字节校验避免误删，删除暂停状态不再被覆盖',
      '扫描与索引更稳：修复文件改动后失去向量、关窗后后台扫描不续跑、GPS 半球判断错误等问题',
      '后台任务不打架：修复 OCR 并发卡死、缩略图批次互抢、后台整理与前台操作冲突；并修复部分设置重启归零、备份跨机覆盖目录的问题',
    ],
  },
  {
    version: 'v0.14.5',
    date: '2026-12-01',
    tag: '稳定性',
    tagType: 'feature',
    changes: [
      '修复照片信息面板中拍摄时间末尾星期被裁切的问题',
    ],
  },
  {
    version: 'v0.14.3',
    date: '2026-11-09',
    tag: '功能更新',
    tagType: 'feature',
    changes: [
      '批量删除支持随时取消：去重与模糊清理删除照片时可看到阶段与已处理张数，点「取消」即可停下',
      '删除按磁盘实测速度自适应分批，大批量删除不再长时间只转圈、无响应',
    ],
  },
  {
    version: 'v0.14.2',
    date: '2026-11-04',
    tag: '功能更新',
    tagType: 'feature',
    changes: [
      '全库重复照片检测大幅提速：数万张照片下不再卡死，列表随滚动加载，智能选择瞬间完成',
    ],
  },
  {
    version: 'v0.14.1',
    date: '2026-11-02',
    tag: '关键修复',
    tagType: 'feature',
    changes: [
      '修复启动后相机与地点筛选项加载不出来的问题，失败时会明确提示并可重试',
      '修复首次使用暂不安装模型时浏览功能受限，现在未安装模型也能正常使用',
      '修复选择暂不安装模型后语义搜索入口仍显示可用但点击失败的问题',
      '修复扫描入库后新相机与新地点不出现在筛选项中的问题',
    ],
  },
  {
    version: 'v0.14.0',
    date: '2026-11-01',
    tag: '功能更新',
    tagType: 'feature',
    changes: [
      '全新界面与排版：全应用视觉与排版体系重新梳理，信息层级更清晰，浏览与操作更顺手',
      '侧栏筛选重做：筛选条件集中到侧栏统一管理，支持多维度组合筛选',
      '照片信息面板重构：照片关键信息展示更直观',
      '地点筛选更精准：支持精确到区县级，跨城照片不再混为一谈',
      '更灵活的悬停信息：浏览时悬停照片即可查看关键信息',
      '修复大图查看后按 Esc 无法正常退出的问题',
      '修复偶发的搜索无响应与索引停滞问题',
      '语义搜索响应更快，检索与图像处理并行进行',
      '自动标签更准：结合拍摄信息判断画面内容，识别命中率提升',
    ],
  },
  {
    version: 'v0.13.0',
    date: '2026-10-24',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '存储引擎升级：照片索引自动迁移到更轻量的本地格式，并清理约 450MB 旧数据',
      '首次升级会自动重建照片索引，期间搜索暂不可用，请耐心等待',
      '修复启动后停在欢迎页、明明有照片却不显示的问题',
      '修复杀毒软件实时扫描导致启动卡死、长时间未响应的问题（AI 推理改为独立进程）',
      '语义搜索提速约 3 倍，万张级图库检索更流畅',
      '按屏幕可见数量智能加载首屏照片，大屏配小缩略图不再分页等待',
      '照片全部显示完时显示「已显示全部」，不再出现误导性的加载骨架',
      '修复按月筛选日期范围漏掉整月的问题',
      '移除照片地图功能',
    ],
  },
  {
    version: 'v0.12.0',
    date: '2026-10-14',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '修复后台整理照片期间搜索一直转圈、迟迟不出结果的问题',
      '修复按文字内容搜索照片一直无结果的问题',
      '修复以图搜图偶发永久卡住的问题',
      '修复预览缓存被误删、同一张图反复等待生成的问题',
      '大图打开更快：2000 万像素以内照片直接显示原图，不再等待后台生成',
      '后台索引速度提升约 2.7 倍，建索引期间前台浏览更跟手',
      '照片卡片更清爽：悬停不再浮出文字，点击卡片即可看大图',
    ],
  },
  {
    version: 'v0.11.22',
    date: '2026-10-14',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '修复按文字内容搜索照片一直无结果的问题',
      '修复以图搜图偶发永久卡住的问题',
      '修复预览缓存被误删、同一张图反复等待生成的问题',
      '大图打开更快：2000 万像素以内照片直接显示原图，不再等待后台生成',
      '后台索引速度提升约 2.7 倍，建索引期间前台浏览更跟手',
      '后台预读与前台查看分道，预读再慢也堵不住正在看的图',
    ],
  },
  {
    version: 'v0.11.21',
    date: '2026-10-09',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '修复后台整理照片期间搜索一直转圈、迟迟不出结果的问题',
      '搜索出错时给出明确提示，不再误以为「确实没有相关照片」',
      '搜索加载时右侧信息栏与网格同步显示骨架占位，不再整段消失',
      '照片卡片更清爽：悬停不再浮出文字信息，右下角显示节日角标',
    ],
  },
  {
    version: 'v0.11.20',
    date: '2026-10-06',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '后台任务更聪明：自动感知电池、内存与发热，边浏览边整理更流畅',
      '自动索引默认开启：新增、修改的照片自动入库，无需手动操作',
      '索引进度区分「整理目录」与「识别照片」阶段，数字不再先快后慢',
      '修复以图搜图在大量照片时偶尔要等很久才出结果的问题',
      '大图查看更清晰：100% 缩放直接显示原图，细节更锐利',
      '修复部分弹窗被右侧信息栏遮挡、表单点击没反应的问题',
    ],
  },
  {
    version: 'v0.11.19',
    date: '2026-10-05',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '照片信息面板：新增文件大小，支持复制路径、在文件夹中显示',
      '网格浏览降噪：卡片信息收纳进悬停浮层，日期标尺滚动跟随',
      '悬停照片显示时间、地点、标签与节日',
      '修复部分场景下内容区整体空白的问题',
    ],
  },
  {
    version: 'v0.11.18',
    date: '2026-10-04',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '修复「月份+颜色」组合筛选时混入其他年份照片的问题',
      '大图查看：放大立即加载原图，不再需要放到 200% 才清晰',
      '回忆页视觉焕新，胶片条支持滚轮、拖拽和箭头切换',
      '导出备份改用系统另存为对话框，自选保存位置',
      '正在查看的照片预览生成明显提速',
    ],
  },
  {
    version: 'v0.11.17',
    date: '2026-10-01',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '修复图片信息面板标题在内容较长时被遮挡的问题',
    ],
  },
  {
    version: 'v0.11.16',
    date: '2026-10-01',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '界面更紧凑：侧栏标签列表单行显示，同屏可见内容翻倍',
      '照片信息面板：基本信息新增「格式」「像素量」，预览图完整展示不再裁切',
      '自动归类：预览展示归类依据关键词，分类可筛选，应用/撤销前二次确认',
      '搜索下拉：我的标签胶囊视觉优化，AI 标签用星标标识',
      '修复应用启动时可能发生的崩溃'
    ]
  },
  {
    version: 'v0.11.15',
    date: '2026-09-27',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '修复竖拍照片缩略图方向错误、比例异常的问题',
      '修复系统回收站等隐藏目录的照片误入图库',
      '优化网格浏览：滚动更顺滑，消除图片闪烁与跳动'
    ]
  },
  {
    version: 'v0.11.14',
    date: '2026-09-25',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '照片地图搜索联动：地图中搜索时自动切换为「搜索结果」视图，只显示命中且带定位的照片',
      '修复网格视图照片抖动、滚动时滚动条突然跳回顶部，页面滚动更平稳',
      '修复文字搜索被拆字误匹配：搜「月亮」不再误命中仅含「亮」字的 OCR 内容'
    ]
  },
  {
    version: 'v0.11.13',
    date: '2026-09-22',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '修复缩略图逐张慢显：滚动浏览即时出图不再一张张等待，网格更流畅'
    ]
  },
  {
    version: 'v0.11.12',
    date: '2026-09-21',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '新增「以图搜图」入口，相似照片一键查找',
      '缩略图加载批量优化，浏览更流畅、更省系统资源',
      '滚动方向预取，缩略图即时出现不等待',
      '搜索无结果时给出引导提示，更快找到方向',
      '修复大图查看器底部缩略图墙部分不显示的问题'
    ]
  },
  {
    version: 'v0.11.11',
    date: '2026-09-19',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '修复竖拍照片缩略图横躺显示的问题',
      '网格视图布局更紧凑，照片信息展示更清晰'
    ]
  },
  {
    version: 'v0.11.9',
    date: '2026-09-16',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '批量删除大幅提速：整批照片一次送入回收站，50 张从约 70 秒降到 0.5 秒，整理大库不再干等',
      '删除后数字全同步：工具栏总数、侧栏年月计数、日历热力图、地图位置补全立即更新，不再显示删除前的旧数字',
      '重复检测界面重做：顶部常驻真实的重复组数与可释放空间，底部批量条一键「保留最大 / 保留最新」，保留项带角标，照片时间精确到分秒',
      '图片信息改为右侧抽屉：看信息不再挡住画面，可与检测窗口同时开着边看边选，Esc 或右上角即可收起',
      '全库去重入口：侧栏「清理」可直接扫描整库，扫描过程随时关闭即取消',
      '修复重复检测在万级照片库下的崩溃，以及检测窗口缩略图延迟显示、标题栏跟随滚动等问题'
    ]
  },
  {
    version: 'v0.11.8',
    date: '2026-09-13',
    tag: 'feature',
    tagType: 'feature',
    changes: [
      '网格多选升级：悬停图片浮现勾选框，点击即进入选择模式；支持 Ctrl+点击快速选中、Shift+点击范围选择，挑图整理效率大幅提升',
      '滚动浏览更顺滑：回到上方时已看过的图片直接显示，不再闪回模糊重新加载'
    ]
  },
  {
    version: 'v0.11.7',
    date: '2026-09-13',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '语义搜索卡死根治：向量索引异常时自动降级为高速检索（亚秒级响应），后台自动重建索引自愈，不再出现搜索超时无结果',
      '大图浏览体验升级：浏览到首尾时有轻量回弹与位置提示，导航箭头常驻不闪烁',
      '切图更流畅：切换图片不再压暗闪烁，原图就绪后无缝替换，快速翻页节奏更顺'
    ]
  },
  {
    version: 'v0.11.6',
    date: '2026-09-12',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '语义搜索提速：修复索引碎片化导致的查询卡顿，海量照片库搜索恢复毫秒级响应',
      '资源调度升级：后台任务并发随电脑硬件与使用状态动态调整，前台操作始终流畅',
      '搜索去重：同一关键词的重复搜索不再排队重复执行，后台任务繁忙时反复点击也能快速返回',
      '更新提示纠偏：下载被后台任务阻断时如实提示任务进行中，不再误报「检查更新失败」'
    ]
  },
  {
    version: 'v0.11.5',
    date: '2026-09-12',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '索引回退 CPU 后速度修复：显卡不可用时不再被误降为逐张处理，索引速度恢复约 10 倍',
      '外接硬盘限流更可靠：部分移动硬盘不再绕过慢速盘保护，缩略图生成更快',
    ]
  },
  {
    version: 'v0.11.4',
    date: '2026-09-12',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      'GPU 加速兼容性增强：优先使用独立显卡加速索引，自动规避老旧核显驱动问题',
      '移动硬盘缩略图提速：自动限制慢速盘并发读取，减少磁头寻道，整体更快'
    ]
  },
  {
    version: 'v0.11.3',
    date: '2026-09-12',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '后台索引开销大幅降低：进度无变化不再重复推送，索引期间浏览更流畅'
    ]
  },
  {
    version: 'v0.11.2',
    date: '2026-09-11',
    tag: 'fix',
    tagType: 'feature',
    changes: [
      '修复自动更新失败的问题：旧版本现在可以正常在线升级',
      '注意：0.11.1 及更早版本需从官网手动下载安装一次本版本，之后的自动更新将正常工作'
    ]
  },
  {
    version: 'v0.11.1',
    date: '2026-09-10',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '修复缩略图补齐：后台批量生成遇到系统保留目录不再静默失败，缺失的预览图可自动补齐',
      '索引进度实时可见：后台自动续跑索引时不再停留在「正在准备」，实时显示已识别张数',
      '修复活动中心进度显示自相矛盾、内存占用显示为 0 的问题',
      '活动中心「并发」改为「执行中」，真实反映正在干活的任务数'
    ]
  },
  {
    version: 'v0.11.0',
    date: '2026-09-06',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '改版为内置离线矢量地图，无需联网、无需授权即可查看照片足迹',
      '移除人脸分组功能，专注照片内容理解',
      '优化 AI 搜索精度，支持更复杂的语义描述',
      '新增批量导出功能',
      '优化启动速度，减少白屏时间'
    ]
  },
  {
    version: 'v0.8.0',
    date: '2026-06-15',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '新增自动标签功能',
      '新增相似照片去重',
      '优化时间线浏览体验',
      '改进缩略图加载速度'
    ]
  },
  {
    version: 'v0.7.0',
    date: '2026-04-20',
    tag: 'latest',
    tagType: 'feature',
    changes: [
      '新增人脸识别与人物相册',
      '新增以图搜图功能',
      '优化搜索结果排序',
      '改进设置界面'
    ]
  },
  {
    version: 'v0.6.0',
    date: '2026-02-10',
    tag: 'initial',
    tagType: 'initial',
    changes: [
      'AI 语义搜索（文字找图）',
      '时间线浏览',
      '标签管理',
      '相册整理',
      '本地存储，隐私保护'
    ]
  }
]
</script>

<style scoped>
.page-hero {
  padding: 160px 0 80px;
  text-align: center;
  background: linear-gradient(180deg, #ffffff 0%, var(--bg) 100%);
  border-bottom: 1px solid var(--border);
}

.page-hero h1 {
  font-family: var(--font-sans);
  font-size: 44px;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 16px;
}

.page-hero p {
  font-size: 18px;
  color: var(--text-secondary);
}

/* Versions Timeline */
.versions {
  padding: 120px 0;
}

.timeline {
  max-width: 820px;
  margin: 0 auto;
  position: relative;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 8px;
  top: 8px;
  bottom: 8px;
  width: 2px;
  background: var(--border);
}

.version-item {
  position: relative;
  padding-left: 48px;
  margin-bottom: 32px;
}

.version-item:last-child {
  margin-bottom: 0;
}

.version-dot {
  position: absolute;
  left: 0;
  top: 32px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: var(--bg-elevated);
  border: 3px solid var(--text-muted);
  z-index: 1;
}

.version-dot.latest {
  border-color: var(--primary);
  background: var(--primary);
  box-shadow: 0 0 0 4px var(--primary-light);
}

.version-dot.feature {
  border-color: var(--success);
  background: var(--success);
  box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.15);
}

.version-dot.initial {
  border-color: var(--text-secondary);
  background: var(--text-secondary);
  box-shadow: 0 0 0 4px rgba(100, 116, 139, 0.15);
}

.version-card {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 32px;
  transition: all 0.2s ease;
}

.version-card:hover {
  border-color: #cbd5e1;
  box-shadow: var(--shadow-lg);
  transform: translateY(-2px);
}

.version-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 20px;
  padding-bottom: 20px;
  border-bottom: 1px solid var(--border);
}

.version-title {
  display: flex;
  align-items: center;
  gap: 12px;
  flex-wrap: wrap;
}

.version-title h3 {
  font-family: var(--font-sans);
  font-size: 22px;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.01em;
}

.version-tag {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 500;
}

.version-tag.latest {
  background: var(--primary-light);
  color: var(--primary);
}

.version-tag.feature {
  background: rgba(16, 185, 129, 0.12);
  color: var(--success);
}

.version-tag.initial {
  background: var(--bg);
  color: var(--text-secondary);
  border: 1px solid var(--border);
}

.version-date {
  font-size: 14px;
  color: var(--text-secondary);
  font-variant-numeric: tabular-nums;
}

.version-changes {
  list-style: none;
}

.version-changes li {
  position: relative;
  padding: 8px 0 8px 24px;
  font-size: 15px;
  color: var(--text-secondary);
  line-height: 1.7;
}

.version-changes li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 16px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: var(--primary);
}

/* CTA */
.cta {
  padding: 0 0 120px;
}

.cta-card {
  text-align: center;
  background: var(--brand-gradient);
  border-radius: var(--radius-xl);
  padding: 80px 40px;
  color: #ffffff;
}

.cta-card h2 {
  font-family: var(--font-sans);
  font-size: 36px;
  font-weight: 700;
  letter-spacing: -0.02em;
  margin-bottom: 12px;
}

.cta-card p {
  font-size: 17px;
  opacity: 0.9;
  margin-bottom: 32px;
}

.cta-card .btn-primary {
  background: #ffffff;
  color: var(--primary);
}

.cta-card .btn-primary:hover {
  background: #f8fafc;
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
}

.cta-note {
  display: block;
  margin-top: 16px;
  font-size: 14px;
  opacity: 0.8;
}

/* Responsive */
@media (max-width: 768px) {
  .page-hero {
    padding: 120px 0 60px;
  }

  .page-hero h1 {
    font-size: 32px;
  }

  .versions {
    padding: 80px 0;
  }

  .version-item {
    padding-left: 36px;
  }

  .version-dot {
    left: -2px;
    top: 28px;
    width: 16px;
    height: 16px;
  }

  .version-card {
    padding: 24px;
  }

  .version-header {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .version-title h3 {
    font-size: 19px;
  }

  .version-changes li {
    font-size: 14px;
  }

  .cta-card {
    padding: 56px 24px;
  }

  .cta-card h2 {
    font-size: 28px;
  }
}
</style>