<script setup>
import PageHeader from '../components/PageHeader.vue'
import { ref, onMounted, onBeforeUnmount } from 'vue'

// Messages go to a Cloudflare Worker (contact-worker/ in this repo), which checks
// Turnstile and emails them to me. The site key is public by design.
const CONTACT_ENDPOINT = 'https://contact.shirofpv.com/'
const TURNSTILE_SITE_KEY = '0x4AAAAAAFRZEXoICISwobSJ'

const turnstileEl = ref(null)
let widgetId = null

function renderTurnstile() {
  if (!window.turnstile || !turnstileEl.value || widgetId !== null) return
  widgetId = window.turnstile.render(turnstileEl.value, { sitekey: TURNSTILE_SITE_KEY, theme: 'dark' })
}

onMounted(() => {
  if (window.turnstile) return renderTurnstile()
  const s = document.createElement('script')
  s.src = 'https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit'
  s.async = true
  s.onload = renderTurnstile
  document.head.appendChild(s)
})

onBeforeUnmount(() => {
  if (widgetId !== null) window.turnstile?.remove(widgetId)
  widgetId = null
})

const form = ref({ name: '', email: '', message: '', botcheck: '' })
const submitted = ref(false)
const isSubmitting = ref(false)
const submitError = ref('')

const socials = [
  {
    name: 'GitHub',
    handle: '@ShiroFPV',
    url: 'https://github.com/ShiroFPV',
    description: 'Check out my open-source projects and flight controller designs.',
    color: '#e9e9eb',
  },
  {
    name: 'BasilFPV Discord',
    handle: '@shiro1930',
    url: 'https://discord.gg/pcVA5Mjgy2',
    description: "Not my server, but it's the FPV Discord I'm most active in. Come say hi.",
    color: '#e9e9eb',
  },
  {
    name: 'Email',
    handle: 'shirofpv@gmail.com',
    url: 'mailto:shirofpv@gmail.com',
    description: 'For collaborations, questions, or just to say hi.',
    color: '#d4d5d9',
  },
]

async function handleSubmit() {
  // Honeypot: bots fill hidden fields, humans don't.
  if (form.value.botcheck) return

  isSubmitting.value = true
  submitError.value = ''

  try {
    const turnstileToken = widgetId !== null ? window.turnstile.getResponse(widgetId) : ''
    if (!turnstileToken) {
      submitError.value = 'Please wait for the spam check to finish, then try again.'
      return
    }

    const response = await fetch(CONTACT_ENDPOINT, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        name: form.value.name,
        email: form.value.email,
        message: form.value.message,
        turnstileToken,
      }),
    })

    const result = await response.json().catch(() => ({}))
    if (!result.success) {
      window.turnstile?.reset(widgetId)
      submitError.value = result.message || 'Could not send message right now. Please try again in a moment.'
      return
    }

    submitted.value = true
    form.value = { name: '', email: '', message: '', botcheck: '' }
  } catch {
    window.turnstile?.reset(widgetId)
    submitError.value = 'Could not send message right now. Please try again in a moment.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

<template>
  <div class="pg-pad">
    <div class="page-shell">

      <PageHeader
        label="Get in Touch"
        title="Hit Me "
        accent="Up"
        sub="Whether you want to collaborate on hardware projects, talk FPV, or just say hi — I'm always down to chat."
      />

      <div class="grid md:grid-cols-2 gap-6 sm:gap-10">

        <div class="space-y-4">
          <h2 class="text-xl font-bold text-white mb-6">Find me online</h2>
          <a
            v-for="social in socials"
            :key="social.name"
            :href="social.url"
            target="_blank"
            rel="noopener noreferrer"
            class="glass-card card-hover rounded-[4px] p-5 flex items-start gap-4 block"
          >
            <div>
              <div class="flex items-center gap-2 mb-1">
                <span class="font-bold text-white">{{ social.name }}</span>
                <span class="text-sm font-medium" :style="`color: ${social.color}`">{{ social.handle }}</span>
              </div>
              <p class="text-gray-400 text-sm">{{ social.description }}</p>
            </div>
          </a>
        </div>

        <div>
          <h2 class="text-xl font-bold text-white mb-6">Send a message</h2>

          <Transition name="page" mode="out-in">
            <div v-if="submitted" class="glass-card rounded-[4px] p-8 text-center">
              <h3 class="text-xl font-bold text-white mb-2">Message received!</h3>
              <p class="text-gray-400">Thanks for reaching out. I'll get back to you soon.</p>
              <button
                class="mt-6 btn-outline text-sm"
                @click="submitted = false"
              >
                Send another
              </button>
            </div>

            <form
              v-else
              name="contact"
              class="glass-card rounded-[4px] p-6 space-y-4"
              @submit.prevent="handleSubmit"
            >
              <input
                v-model="form.botcheck"
                type="checkbox"
                name="botcheck"
                class="hidden"
                tabindex="-1"
                autocomplete="off"
                aria-hidden="true"
              />

              <div>
                <label class="block text-sm font-medium text-gray-300 mb-1.5" for="name">Name</label>
                <input
                  id="name"
                  v-model="form.name"
                  name="name"
                  type="text"
                  required
                  placeholder="Your name"
                  class="w-full px-4 py-3 rounded-[3px] text-white placeholder-gray-500 text-sm transition-colors focus:outline-none focus:ring-2"
                  style="background: rgba(255,255,255,0.05); border: 1px solid rgba(233, 233, 235, 0.18);"
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-300 mb-1.5" for="email">Email</label>
                <input
                  id="email"
                  v-model="form.email"
                  name="email"
                  type="email"
                  required
                  placeholder="your@email.com"
                  class="w-full px-4 py-3 rounded-[3px] text-white placeholder-gray-500 text-sm transition-colors focus:outline-none focus:ring-2"
                  style="background: rgba(255,255,255,0.05); border: 1px solid rgba(233, 233, 235, 0.18);"
                />
              </div>

              <div>
                <label class="block text-sm font-medium text-gray-300 mb-1.5" for="message">Message</label>
                <textarea
                  id="message"
                  v-model="form.message"
                  name="message"
                  required
                  rows="5"
                  placeholder="What's on your mind?"
                  class="w-full px-4 py-3 rounded-[3px] text-white placeholder-gray-500 text-sm transition-colors focus:outline-none focus:ring-2 resize-none"
                  style="background: rgba(255,255,255,0.05); border: 1px solid rgba(233, 233, 235, 0.18);"
                ></textarea>
              </div>

              <div ref="turnstileEl" class="min-h-[65px]"></div>

              <p v-if="submitError" class="text-sm text-red-300">{{ submitError }}</p>

              <button :disabled="isSubmitting" type="submit" class="btn-primary w-full text-sm font-semibold disabled:opacity-70 disabled:cursor-not-allowed">
                {{ isSubmitting ? 'Sending...' : 'Send Message' }}
              </button>

              <p class="text-xs text-gray-500 leading-relaxed">
                Your name and email are only used to reply to your message and are never stored or shared. Protected by Cloudflare Turnstile.
              </p>
            </form>
          </Transition>
        </div>

      </div>
    </div>
  </div>
</template>
