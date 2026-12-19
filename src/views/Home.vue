<template>
  <div class="home">
    <!-- Hero -->
    <section class="hero">
      <div class="container">
        <div class="hero-content">
      <span class="badge">{{ c.home.badge }}</span>
      <h1 class="hero-title">{{ c.home.heroTitle }}</h1>
      <p class="hero-subtitle" v-html="c.home.heroSubtitle"></p>
          <div class="hero-actions">
            <router-link :to="loc('/download')" class="btn btn-primary btn-large">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"/>
                <polyline points="7 10 12 15 17 10"/>
                <line x1="12" y1="15" x2="12" y2="3"/>
              </svg>
              {{ c.common.freeDownload }}
            </router-link>
            <router-link :to="loc('/features')" class="btn btn-secondary btn-large">
              {{ c.common.viewFeatures }}
            </router-link>
          </div>
          <div class="hero-stats">
            <div class="stat">
              <span class="stat-num">{{ c.home.statsInstant }}</span>
              <span class="stat-label">{{ c.home.statsInstantLabel }}</span>
            </div>
            <div class="stat-divider"></div>
            <div class="stat">
              <span class="stat-num">{{ c.home.statsLocal }}</span>
              <span class="stat-label">{{ c.home.statsLocalLabel }}</span>
            </div>
            <div class="stat-divider"></div>
            <div class="stat">
              <span class="stat-num">{{ c.home.statsZero }}</span>
              <span class="stat-label">{{ c.home.statsZeroLabel }}</span>
            </div>
          </div>
        </div>

        <div class="hero-shot">
          <div class="hero-shot-window">
            <div class="hero-shot-bar">
              <span class="hero-shot-dots"><i></i><i></i><i></i></span>
              <span class="hero-shot-title">SeekPhoto · {{ c.home.heroShotTitle }}</span>
            </div>
            <img :src="img('app-search-results')" :alt="c.home.heroShotAlt" />
          </div>
        </div>
      </div>
    </section>

    <!-- 信任栏：基于可核验的事实，不编造数字 -->
    <section class="trust">
      <div class="container">
        <div class="trust-bar">
          <router-link :to="loc('/changelog')" class="trust-item">
            <span class="trust-icon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <circle cx="12" cy="12" r="10"/>
                <polyline points="12 6 12 12 16 14"/>
              </svg>
            </span>
            <span class="trust-text">
              <strong>{{ c.home.trustUpdatesValue }}</strong>
              <small>{{ c.home.trustUpdatesLabel }}</small>
            </span>
          </router-link>
          <router-link :to="loc('/privacy')" class="trust-item">
            <span class="trust-icon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
                <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
              </svg>
            </span>
            <span class="trust-text">
              <strong>{{ c.home.trustPrivacyValue }}</strong>
              <small>{{ c.home.trustPrivacyLabel }}</small>
            </span>
          </router-link>
          <router-link :to="loc('/guide')" class="trust-item">
            <span class="trust-icon">
              <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/>
                <path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/>
              </svg>
            </span>
            <span class="trust-text">
              <strong>{{ c.home.trustGuideValue }}</strong>
              <small>{{ c.home.trustGuideLabel }}</small>
            </span>
          </router-link>
        </div>
      </div>
    </section>

    <!-- 核心特性 -->
    <section class="features">
      <div class="container">
        <div class="section-header">
          <span class="section-label">{{ c.home.featuresLabel }}</span>
          <h2 class="section-title">{{ c.home.featuresTitle }}</h2>
          <p class="section-desc">{{ c.home.featuresDesc }}</p>
        </div>

        <div class="feature-grid">
          <div class="feature-card" v-for="feature in features" :key="feature.title">
            <div class="feature-icon" v-html="feature.icon"></div>
            <h3>{{ feature.title }}</h3>
            <p>{{ feature.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 功能预览：真实应用界面 + 要点 -->
    <section class="demo">
      <div class="container">
        <div class="section-header">
          <span class="section-label">{{ c.home.demoLabel }}</span>
          <h2 class="section-title">{{ c.home.demoTitle }}</h2>
          <p class="section-desc">{{ c.home.demoDesc }}</p>
        </div>

        <div class="showcase">
          <div class="showcase-window">
            <div class="showcase-bar">
              <span class="showcase-dots"><i></i><i></i><i></i></span>
              <span class="showcase-title">{{ c.home.showcaseTitle }}</span>
            </div>
            <img :src="img('app-smart-search')" :alt="c.home.showcaseAlt" loading="lazy" />
          </div>

          <div class="showcase-points">
            <div class="showcase-point" v-for="scene in scenes" :key="scene.key">
              <span class="showcase-point-mark"></span>
              <div>
                <h3>{{ scene.label }}</h3>
                <p>{{ scene.caption }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 使用场景 -->
    <section class="scenarios">
      <div class="container">
        <div class="section-header">
          <span class="section-label">{{ c.home.scenariosLabel }}</span>
          <h2 class="section-title">{{ c.home.scenariosTitle }}</h2>
          <p class="section-desc">{{ c.home.scenariosDesc }}</p>
        </div>

        <div class="scenario-grid">
          <div class="scenario-card" v-for="scenario in scenarios" :key="scenario.title">
            <div class="scenario-icon" v-html="scenario.icon"></div>
            <h3>{{ scenario.title }}</h3>
            <p>{{ scenario.desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 为什么选择SeekPhoto -->
    <section class="compare">
      <div class="container">
        <div class="section-header">
          <span class="section-label">{{ c.home.compareLabel }}</span>
          <h2 class="section-title">{{ c.home.compareTitle }}</h2>
          <p class="section-desc">{{ c.home.compareDesc }}</p>
        </div>

        <div class="compare-table">
          <div class="compare-row compare-header">
            <div class="compare-cell compare-feature">{{ c.home.compareFeature }}</div>
            <div class="compare-cell">{{ c.home.compareFolder }}</div>
            <div class="compare-cell">{{ c.home.compareCloud }}</div>
            <div class="compare-cell compare-highlight">{{ c.home.compareSeek }}</div>
          </div>
          <div class="compare-row" v-for="item in compareData" :key="item.feature">
            <div class="compare-cell compare-feature">{{ item.feature }}</div>
            <div class="compare-cell">
              <span v-if="item.folder === 'yes'" class="compare-yes">✓</span>
              <span v-else-if="item.folder === 'no'" class="compare-no">✗</span>
              <span v-else class="compare-mid">{{ item.folder }}</span>
            </div>
            <div class="compare-cell">
              <span v-if="item.cloud === 'yes'" class="compare-yes">✓</span>
              <span v-else-if="item.cloud === 'no'" class="compare-no">✗</span>
              <span v-else class="compare-mid">{{ item.cloud }}</span>
            </div>
            <div class="compare-cell compare-highlight">
              <span v-if="item.seek === 'yes'" class="compare-yes">✓</span>
              <span v-else-if="item.seek === 'no'" class="compare-no">✗</span>
              <span v-else class="compare-mid">{{ item.seek }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 隐私 -->
    <section class="privacy">
      <div class="container">
        <div class="privacy-grid">
          <div class="privacy-item">
            <div class="privacy-icon">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <rect x="3" y="11" width="18" height="11" rx="2" ry="2"/>
                <path d="M7 11V7a5 5 0 0 1 10 0v4"/>
              </svg>
            </div>
            <h3>{{ c.home.privacyItems[0].title }}</h3>
            <p>{{ c.home.privacyItems[0].desc }}</p>
          </div>
          <div class="privacy-item">
            <div class="privacy-icon">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/>
                <circle cx="12" cy="12" r="3"/>
              </svg>
            </div>
            <h3>{{ c.home.privacyItems[1].title }}</h3>
            <p>{{ c.home.privacyItems[1].desc }}</p>
          </div>
          <div class="privacy-item">
            <div class="privacy-icon">
              <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
                <polyline points="14 2 14 8 20 8"/>
                <line x1="16" y1="13" x2="8" y2="13"/>
                <line x1="16" y1="17" x2="8" y2="17"/>
              </svg>
            </div>
            <h3>{{ c.home.privacyItems[2].title }}</h3>
            <p>{{ c.home.privacyItems[2].desc }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- 常见问题 -->
    <section class="faq">
      <div class="container">
        <div class="section-header">
          <span class="section-label">{{ c.home.faqLabel }}</span>
          <h2 class="section-title">{{ c.home.faqTitle }}</h2>
          <p class="section-desc">{{ c.home.faqDesc }}</p>
        </div>
        <div class="faq-list">
          <div class="faq-item" v-for="item in faqs" :key="item.q">
            <h3 class="faq-q">{{ item.q }}</h3>
            <p class="faq-a">{{ item.a }}</p>
          </div>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="cta">
      <div class="container">
        <div class="cta-card">
          <h2>{{ c.home.ctaTitle }}</h2>
          <p>{{ c.home.ctaDesc }}</p>
          <router-link :to="loc('/download')" class="btn btn-primary btn-large">
            {{ c.common.downloadWindows }}
          </router-link>
          <span class="cta-note">{{ c.home.ctaNote }}</span>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { localeFromPath, localizedPath } from '../locales'
import { useSiteContent } from '../composables/useSiteContent'

const c = useSiteContent()
const route = useRoute()
// computed：组件创建早于路由首次解析，一次性求值会把语言冻结在 '/'（=简体）→ 链接丢前缀
const currentLocale = computed(() => localeFromPath(route.path))
// 站内链接保持当前语言
const loc = (b: string) => localizedPath(b, currentLocale.value)

// 图标按 key 映射（语言无关，留在组件内）
const featureIcons: Record<string, string> = {
  textSearch: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="8"/><line x1="21" y1="21" x2="16.65" y2="16.65"/></svg>',
  imageSearch: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>',
  timeline: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>',
  tags: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20.59 13.41l-7.17 7.17a2 2 0 0 1-2.83 0L2 12V2h10l8.59 8.59a2 2 0 0 1 0 2.82z"/><line x1="7" y1="7" x2="7.01" y2="7"/></svg>',
  albums: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>',
  ocr: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="8" y1="13" x2="16" y2="13"/><line x1="8" y1="17" x2="14" y2="17"/></svg>',
}
const scenarioIcons: Record<string, string> = {
  travel: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>',
  baby: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>',
  work: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>',
  moment: '<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>',
}

// 文案全部来自 i18n；图标按 key 补回
const features = computed(() =>
  (c.value.home.features as unknown as any[]).map((f) => ({ ...f, icon: featureIcons[f.key] }))
)
const scenarios = computed(() =>
  (c.value.home.scenarios as unknown as any[]).map((s) => ({ ...s, icon: scenarioIcons[s.key] }))
)
const compareData = computed(() => c.value.home.compareData as unknown as any[])
const faqs = computed(() => c.value.home.faqs as unknown as any[])

const base = import.meta.env.BASE_URL
const img = (name: string) => `${base}images/${name}.jpg`

// 功能要点沿用多语言文案里的五幕 caption（去掉 query，画廊只展示 label + 说明）
const scenes = computed(() =>
  (c.value.home.demoScenes as unknown as Array<{ key: string; label: string; caption: string }>)
    .map(({ key, label, caption }) => ({ key, label, caption }))
)
</script>

<style scoped>
/* Hero */
.hero {
  padding: 180px 0 120px;
  text-align: center;
  background: linear-gradient(180deg, #ffffff 0%, var(--bg) 100%);
}

.hero-content {
  max-width: 760px;
  margin: 0 auto;
}

.badge {
  display: inline-block;
  padding: 6px 16px;
  background: var(--primary-light);
  color: var(--primary);
  font-size: 13px;
  font-weight: 500;
  border-radius: 20px;
  margin-bottom: 24px;
}

.hero-title {
  font-family: var(--font-sans);
  font-size: 64px;
  font-weight: 700;
  line-height: 1.1;
  letter-spacing: -0.02em;
  margin-bottom: 24px;
  color: var(--text-primary);
}

.hero-subtitle {
  font-size: 18px;
  color: var(--text-secondary);
  line-height: 1.8;
  margin-bottom: 40px;
}

.hero-actions {
  display: flex;
  gap: 16px;
  justify-content: center;
}

.hero-actions .btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.hero-shot {
  max-width: 1080px;
  margin: 72px auto 0;
}

.hero-shot-window {
  border: 1px solid var(--border);
  border-radius: 14px;
  overflow: hidden;
  background: var(--bg-elevated);
  box-shadow: 0 24px 70px rgba(30, 27, 75, 0.14), 0 4px 16px rgba(30, 27, 75, 0.06);
}

.hero-shot-bar {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 18px;
  border-bottom: 1px solid var(--border);
  background: var(--bg);
}

.hero-shot-dots {
  display: inline-flex;
  gap: 6px;
}

.hero-shot-dots i {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: var(--border);
}

.hero-shot-dots i:first-child { background: #ff5f57; }
.hero-shot-dots i:nth-child(2) { background: #febc2e; }
.hero-shot-dots i:last-child { background: #28c840; }

.hero-shot-title {
  font-size: 13px;
  color: var(--text-muted);
}

.hero-shot img {
  display: block;
  width: 100%;
  height: auto;
}

.hero-stats {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 32px;
  margin-top: 56px;
  padding-top: 40px;
  border-top: 1px solid var(--border);
}

.stat {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.stat-num {
  font-family: var(--font-sans);
  font-size: 32px;
  font-weight: 700;
  color: var(--primary);
  line-height: 1;
}

.stat-label {
  font-size: 13px;
  color: var(--text-secondary);
}

.stat-divider {
  width: 1px;
  height: 32px;
  background: var(--border);
}

/* Features */
.features {
  padding: 120px 0;
}

.feature-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.feature-card {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 40px 32px;
  transition: all 0.2s ease;
}

.feature-card:hover {
  border-color: #cbd5e1;
  box-shadow: var(--shadow-lg);
  transform: translateY(-2px);
}

.feature-icon {
  width: 48px;
  height: 48px;
  border-radius: var(--radius-sm);
  background: var(--primary-light);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 24px;
  color: var(--primary);
}

.feature-card h3 {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 12px;
}

.feature-card p {
  color: var(--text-secondary);
  font-size: 15px;
  line-height: 1.7;
}

/* Demo */
.demo {
  padding: 120px 0;
  background: var(--bg-elevated);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.showcase {
  display: grid;
  grid-template-columns: minmax(0, 1.55fr) minmax(0, 1fr);
  gap: 56px;
  align-items: center;
  margin-top: 56px;
}

.showcase-window {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: var(--radius-xl);
  overflow: hidden;
  box-shadow: var(--shadow-lg);
}

.showcase-bar {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 14px 18px;
  border-bottom: 1px solid var(--border);
  background: var(--bg-elevated);
}

.showcase-dots {
  display: inline-flex;
  gap: 7px;
}

.showcase-dots i {
  width: 11px;
  height: 11px;
  border-radius: 50%;
  background: var(--border);
}

.showcase-dots i:first-child { background: #ff6b6b; }
.showcase-dots i:nth-child(2) { background: #ffd166; }
.showcase-dots i:nth-child(3) { background: #4ecb71; }

.showcase-title {
  font-size: 13px;
  color: var(--text-secondary);
}

.showcase-window img {
  display: block;
  width: 100%;
  height: auto;
}

.showcase-points {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.showcase-point {
  display: flex;
  gap: 16px;
  padding: 18px 20px;
  border: 1px solid transparent;
  border-radius: var(--radius-lg);
  transition: all 0.2s ease;
}

.showcase-point:hover {
  background: var(--bg);
  border-color: var(--border);
}

.showcase-point-mark {
  flex: 0 0 auto;
  width: 10px;
  height: 10px;
  margin-top: 7px;
  border-radius: 50%;
  background: var(--primary);
  box-shadow: 0 0 0 4px var(--primary-light);
}

.showcase-point h3 {
  margin: 0 0 6px;
  font-size: 16px;
  font-weight: 600;
  color: var(--text);
}

.showcase-point p {
  margin: 0;
  font-size: 14px;
  line-height: 1.65;
  color: var(--text-secondary);
}

/* 信任栏 */
.trust {
  padding: 28px 0;
  background: var(--bg);
  border-bottom: 1px solid var(--border);
}

.trust-bar {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.trust-item {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 14px;
  padding: 12px 16px;
  color: inherit;
  text-decoration: none;
  border-radius: var(--radius-lg);
  transition: background 0.2s ease;
}

.trust-item:hover {
  background: var(--bg-elevated);
}

.trust-icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex: 0 0 auto;
  width: 42px;
  height: 42px;
  border-radius: 12px;
  background: var(--primary-light);
  color: var(--primary);
}

.trust-text {
  display: flex;
  flex-direction: column;
  gap: 2px;
}

.trust-text strong {
  font-size: 16px;
  font-weight: 600;
  color: var(--text);
}

.trust-text small {
  font-size: 13px;
  color: var(--text-secondary);
}

/* Scenarios */
.scenarios {
  padding: 120px 0;
  background: var(--bg-elevated);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.scenario-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 24px;
}

.scenario-card {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 32px 24px;
  text-align: center;
  transition: all 0.2s ease;
}

.scenario-card:hover {
  border-color: var(--primary);
  box-shadow: var(--shadow-lg);
  transform: translateY(-2px);
}

.scenario-icon {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--primary-light);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  color: var(--primary);
}

.scenario-card h3 {
  font-size: 17px;
  font-weight: 600;
  margin-bottom: 10px;
}

.scenario-card p {
  color: var(--text-secondary);
  font-size: 14px;
  line-height: 1.7;
}

/* Compare */
.compare {
  padding: 120px 0;
}

.compare-table {
  max-width: 880px;
  margin: 48px auto 0;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  background: var(--bg-elevated);
}

.compare-row {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr 1fr;
  border-bottom: 1px solid var(--border);
}

.compare-row:last-child {
  border-bottom: none;
}

.compare-row.compare-header {
  background: var(--bg);
  font-weight: 600;
  font-size: 15px;
}

.compare-cell {
  padding: 16px 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  color: var(--text-secondary);
}

.compare-cell.compare-feature {
  justify-content: flex-start;
  color: var(--text-primary);
  font-weight: 500;
}

.compare-cell.compare-highlight {
  background: var(--primary-light);
  color: var(--primary);
  font-weight: 500;
}

.compare-row.compare-header .compare-cell.compare-highlight {
  color: var(--primary);
}

.compare-yes {
  color: var(--success);
  font-weight: 700;
  font-size: 18px;
}

.compare-no {
  color: var(--text-muted);
  font-size: 18px;
}

.compare-mid {
  font-size: 13px;
}

/* Privacy */
.privacy {
  padding: 120px 0;
  background: var(--bg-elevated);
  border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
}

.privacy-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.privacy-item {
  text-align: center;
  padding: 40px 24px;
}

.privacy-icon {
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: var(--primary-light);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 20px;
  color: var(--primary);
}

.privacy-item h3 {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 10px;
}

.privacy-item p {
  color: var(--text-secondary);
  font-size: 15px;
  line-height: 1.7;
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

/* FAQ */
.faq {
  padding: 120px 0;
}

.faq-list {
  max-width: 880px;
  margin: 48px auto 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.faq-item {
  background: var(--bg-elevated);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 28px 32px;
}

.faq-q {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 12px;
  color: var(--text-primary);
}

.faq-a {
  font-size: 15px;
  line-height: 1.8;
  color: var(--text-secondary);
}

/* Animations */
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(8px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes blink {
  0%, 50% { opacity: 1; }
  51%, 100% { opacity: 0; }
}

/* Responsive */
@media (max-width: 968px) {
  .feature-grid,
  .privacy-grid {
    grid-template-columns: 1fr;
  }

  .scenario-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .showcase {
    grid-template-columns: 1fr;
    gap: 32px;
  }

  .trust-bar {
    grid-template-columns: 1fr;
    gap: 4px;
  }
}

@media (max-width: 768px) {
  .hero {
    padding: 140px 0 80px;
  }

  .hero-title {
    font-size: 40px;
  }

  .hero-subtitle {
    font-size: 16px;
  }

  .hero-subtitle br {
    display: none;
  }

  .hero-actions {
    flex-direction: column;
    align-items: center;
  }

  .hero-stats {
    gap: 20px;
  }

  .stat-num {
    font-size: 26px;
  }

  .features,
  .demo,
  .privacy,
  .scenarios,
  .compare,
  .faq {
    padding: 80px 0;
  }

  .showcase-point {
    padding: 14px 12px;
  }

  .scenario-grid {
    grid-template-columns: 1fr;
  }

  .compare-table {
    font-size: 13px;
  }

  .compare-cell {
    padding: 10px 8px;
  }

  .cta-card {
    padding: 56px 24px;
  }

  .cta-card h2 {
    font-size: 28px;
  }
}
</style>
