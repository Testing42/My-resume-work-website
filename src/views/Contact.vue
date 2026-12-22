<template>
  <div class="max-w-6xl mx-auto px-4 sm:px-6 py-10 sm:py-16 animate-fade-up">
    <h1 class="text-4xl font-extrabold text-white text-center mb-3">Contact</h1>
    <p class="text-slate-400 text-center mb-10 max-w-2xl mx-auto">
      Pick a time on the calendar below to book a meeting with me.
    </p>

    <div class="grid gap-8 lg:grid-cols-[minmax(0,1fr)_minmax(0,1.5fr)] items-stretch">
      <!-- Left: what to expect -->
      <div class="bg-surface-card border border-white/10 rounded-2xl p-8 flex flex-col justify-center">
        <h2 class="text-xl font-bold text-white mb-4">What to expect</h2>
        <ul class="space-y-3 text-sm text-slate-300">
          <li v-for="item in expectations" :key="item" class="flex gap-3">
            <span class="text-brand mt-0.5">&#9679;</span>
            <span>{{ item }}</span>
          </li>
        </ul>

        <p v-if="calendlyError" class="text-center text-red-400 text-sm mt-8">{{ calendlyError }}</p>
      </div>

      <!-- Right: booking -->
      <div class="bg-surface-card border border-white/10 rounded-2xl p-2 sm:p-4 overflow-hidden min-w-0">
        <!-- Phones / tablets: Calendly's popup fills the whole screen, so
             nothing can be clipped no matter how narrow the device is. -->
        <div
          v-if="compact"
          class="flex flex-col items-center justify-center text-center gap-5 px-4 py-14 min-h-[24rem]"
        >
          <h2 class="text-xl font-bold text-white">Book a 30 minute call</h2>
          <p class="text-slate-400 max-w-sm text-sm leading-relaxed">
            The calendar opens full screen, then you can close it and come right back here.
          </p>
          <button
            type="button"
            class="px-6 py-3 rounded-xl bg-brand text-white font-semibold shadow-lg shadow-brand/40 hover:bg-brand-dark transition-colors"
            @click="openCalendly"
          >Open the calendar</button>
          <a
            :href="CALENDLY_URL"
            target="_blank"
            rel="noopener noreferrer"
            class="text-sm text-slate-400 hover:text-brand-light underline"
          >or book in a new tab</a>
        </div>

        <!-- Large screens: plenty of width, so the inline calendar is embedded. -->
        <!-- Calendly inline widget begin -->
        <div
          v-else
          ref="calendlyWidget"
          class="calendly-inline-widget"
          :data-url="CALENDLY_INLINE_URL"
        ></div>
        <!-- Calendly inline widget end -->
      </div>
    </div>
  </div>
</template>

<script>
// ------------------------------------------------------------------
// CALENDLY SETUP
// The inline calendar needs a *specific event type* URL. If you change
// the event in Calendly, copy its link and paste it here.
// The two query params strip Calendly's description block and cookie
// banner so the calendar fits without scrolling.
// ------------------------------------------------------------------
const CALENDLY_URL = 'https://calendly.com/morcomputation/30min';
const CALENDLY_INLINE_URL =
  'https://calendly.com/morcomputation/30min?hide_event_type_details=1&hide_gdpr_banner=1';

const WIDGET_SCRIPT_SRC = 'https://assets.calendly.com/assets/external/widget.js';
const WIDGET_CSS_HREF = 'https://assets.calendly.com/assets/external/widget.css';

// index.html already loads the script and stylesheet, so the loader must reuse
// them. Loading a second copy of widget.js makes Calendly initialize the inline
// widget twice, which produces a duplicate, clipped calendar.
let calendlyLoader = null;

function loadCalendlyWidget() {
  if (window.Calendly) return Promise.resolve(window.Calendly);
  if (calendlyLoader) return calendlyLoader;

  calendlyLoader = new Promise((resolve, reject) => {
    const done = () =>
      window.Calendly ? resolve(window.Calendly) : reject(new Error('Calendly loaded but is unavailable'));

    if (!document.querySelector(`link[href="${WIDGET_CSS_HREF}"]`)) {
      const link = document.createElement('link');
      link.rel = 'stylesheet';
      link.href = WIDGET_CSS_HREF;
      document.head.appendChild(link);
    }

    const existing = document.querySelector(`script[src="${WIDGET_SCRIPT_SRC}"]`);
    if (existing) {
      // Still loading from index.html — wait for that copy instead of adding one.
      existing.addEventListener('load', done);
      existing.addEventListener('error', reject);
      return;
    }

    const script = document.createElement('script');
    script.src = WIDGET_SCRIPT_SRC;
    script.async = true;
    script.onload = done;
    script.onerror = reject;
    document.head.appendChild(script);
  });

  return calendlyLoader;
}

export default {
  data() {
    return {
      calendlyError: null,
      CALENDLY_URL,
      CALENDLY_INLINE_URL,
      compact: false,
      expectations: [
        'A 30 minute video call, at a time that works for you.'
      ],
    };
  },
  mounted() {
    // Below the lg breakpoint the two-column layout stacks and the calendar
    // column is narrower than Calendly's inline widget can render comfortably.
    this.query = window.matchMedia('(max-width: 1023px)');
    this.compact = this.query.matches;
    this.onResize = () => {
      const next = this.query.matches;
      if (next === this.compact) return;
      this.compact = next;
      // Rotating to landscape / widening the window: build the inline widget.
      if (!next) this.$nextTick(() => this.initCalendlyInline());
    };
    this.query.addEventListener('change', this.onResize);

    if (!this.compact) this.initCalendlyInline();
  },
  unmounted() {
    if (this.query && this.onResize) this.query.removeEventListener('change', this.onResize);
  },
  methods: {
    async initCalendlyInline() {
      const el = this.$refs.calendlyWidget;
      if (!el) return;
      try {
        const Calendly = await loadCalendlyWidget();
        // Calendly's own auto-scan already embedded it (direct page load)
        if (el.querySelector('iframe') || el.dataset.calendlyInit) return;
        el.dataset.calendlyInit = 'true';
        Calendly.initInlineWidget({ url: CALENDLY_INLINE_URL, parentElement: el });
      } catch {
        this.calendlyError =
          'Calendly could not be reached. Check your connection or ad blocker, then refresh.';
      }
    },
    async openCalendly() {
      this.calendlyError = null;
      try {
        const Calendly = await loadCalendlyWidget();
        Calendly.initPopupWidget({ url: CALENDLY_URL });
      } catch {
        this.calendlyError =
          'Calendly could not be reached. Check your connection or ad blocker, then refresh.';
      }
    },
  },
};
</script>

<style scoped>
/* Only used at the lg breakpoint and up, where the column is wide enough. */
.calendly-inline-widget {
  width: 100% !important;
  min-width: 0 !important;
  height: 46rem !important;
}
</style>
