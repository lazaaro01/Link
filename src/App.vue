<template>
  <div class="page-wrapper">
    <!-- Main Linktree Card Container -->
    <main class="linktree-card">
      <!-- Top Bar: Logo, Stickers & Share -->
      <header class="top-bar">
        <!-- Linktree Star Button -->
        <button 
          class="icon-btn linktree-brand-btn" 
          aria-label="Linktree" 
          title="Linktree"
          @click="openBrandInfo"
        >
          <svg class="star-icon" viewBox="0 0 24 24" fill="currentColor">
            <!-- Linktree 8-spoke asterisk mark -->
            <path d="M11 2h2v6.5h-2V2zm0 13.5h2V22h-2v-6.5zm-5.5-8.5l1.4-1.4 4.6 4.6-1.4 1.4L5.5 7zm11.6 11.6l1.4-1.4-4.6-4.6-1.4 1.4 4.6 4.6zM2 11h6.5v2H2v-2zm13.5 0H22v2h-6.5v-2zm-8.5 7.4l-1.4-1.4 4.6-4.6 1.4 1.4-4.6 4.6zm11.6-11.6l-1.4-1.4-4.6 4.6 1.4 1.4 4.6-4.6z"/>
          </svg>
        </button>

        <!-- Stickers Row -->
        <div class="stickers-row">
          <div class="sticker-item" title="Dev Laptop">
            <img src="/assets/sticker_laptop.png" alt="Laptop Sticker" class="sticker-img sticker-laptop" />
          </div>
          <div class="sticker-item" title="Pointing Hand">
            <img src="/assets/sticker_hand.png" alt="Pointing Hand Sticker" class="sticker-img sticker-hand" />
          </div>
          <div class="sticker-item" title="Starred Folder">
            <img src="/assets/sticker_folder.png" alt="Folder Sticker" class="sticker-img sticker-folder" />
          </div>
          <div class="sticker-item" title="Pixel Sunglasses">
            <img src="/assets/sticker_sunglasses.png" alt="Pixel Sunglasses Sticker" class="sticker-img sticker-sunglasses" />
          </div>
        </div>

        <!-- Share Button -->
        <button 
          class="icon-btn share-btn" 
          aria-label="Compartilhar Perfil" 
          title="Compartilhar"
          @click="handleShareProfile"
        >
          <svg class="share-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M4 12v8a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-8"/>
            <polyline points="16 6 12 2 8 6"/>
            <line x1="12" y1="2" x2="12" y2="15"/>
          </svg>
        </button>
      </header>

      <!-- Profile Section -->
      <section class="profile-section">
        <div class="avatar-wrapper">
          <img 
            :src="avatarSrc" 
            :alt="`Foto de ${profileData.name}`" 
            class="avatar-img"
          />
        </div>

        <h1 class="profile-name">{{ profileData.name }}</h1>

        <p class="profile-bio">
          {{ profileData.bioLine1 }}<br>
          {{ profileData.bioLine2 }}
        </p>

        <!-- Social Icons (LinkedIn & GitHub) -->
        <div class="social-links">
          <a 
            :href="profileData.linkedinUrl" 
            target="_blank" 
            rel="noopener noreferrer" 
            class="social-icon-link linkedin-link"
            aria-label="LinkedIn de Lázaro Vasconcelos"
            title="LinkedIn"
          >
            <svg class="linkedin-icon" viewBox="0 0 24 24" fill="currentColor">
              <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.46 10.9v8.37H9.2V10.9H6.46M7.83 6.64a1.64 1.64 0 1 0 0 3.28 1.64 1.64 0 0 0 0-3.28"/>
            </svg>
          </a>
          <a 
            :href="profileData.githubUrl" 
            target="_blank" 
            rel="noopener noreferrer" 
            class="social-icon-link github-link"
            aria-label="GitHub de Lázaro Vasconcelos"
            title="GitHub"
          >
            <svg class="github-icon" viewBox="0 0 24 24" fill="currentColor">
              <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
            </svg>
          </a>
        </div>
      </section>

      <!-- Links List -->
      <section class="links-section">
        <div 
          v-for="link in links" 
          :key="link.id" 
          class="link-card-container"
        >
          <a 
            :href="link.url" 
            target="_blank" 
            rel="noopener noreferrer" 
            class="link-card"
          >
            <!-- Left Thumbnail -->
            <div class="thumb-container">
              <img :src="link.thumbnail" :alt="link.title" class="link-thumb" />
            </div>

            <!-- Title (Horizontally centered like original Linktree) -->
            <span class="link-title">{{ link.title }}</span>

            <!-- Right Options Button (⋮) -->
            <button 
              class="link-options-btn" 
              aria-label="Opções do link"
              title="Mais opções"
              @click.prevent.stop="openLinkOptions(link)"
            >
              <svg viewBox="0 0 24 24" fill="currentColor" class="dots-icon">
                <circle cx="12" cy="5" r="2"/>
                <circle cx="12" cy="12" r="2"/>
                <circle cx="12" cy="19" r="2"/>
              </svg>
            </button>
          </a>
        </div>
      </section>

      <!-- Bottom Dark Gradient & Footer -->
      <footer class="footer-container">
        <!-- Top Footer Text Links -->
        <nav class="footer-links-nav" aria-label="Links de rodapé">
          <a href="#" @click.prevent="showToast('Preferências de cookies')">Cookie Preferences</a>
          <span class="bullet">•</span>
          <a href="#" @click.prevent="showToast('Denunciar perfil')">Report</a>
          <span class="bullet">•</span>
          <a href="#" @click.prevent="showToast('Política de privacidade')">Privacy</a>
          <span class="bullet">•</span>
          <a href="#" @click.prevent="showToast('Explorar Linktree')">Explore</a>
          <span class="bullet">•</span>
          <a href="#" @click.prevent="showToast('Sobre esta conta')">About this account</a>
          <span class="bullet">•</span>
          <a href="#" @click.prevent="showToast('Mais do Linktree')">More from Linktree</a>
        </nav>

        <!-- "linktr.ee/you" Pill Button -->
        <div v-if="showPill" class="pill-banner-wrapper">
          <a 
            href="https://linktr.ee" 
            target="_blank" 
            rel="noopener noreferrer" 
            class="pill-banner"
          >
            <span class="pill-text">linktr.ee/you</span>
            <button 
              type="button" 
              class="pill-close-btn" 
              aria-label="Fechar banner" 
              @click.prevent.stop="showPill = false"
            >
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" class="close-icon">
                <line x1="18" y1="6" x2="6" y2="18"></line>
                <line x1="6" y1="6" x2="18" y2="18"></line>
              </svg>
            </button>
          </a>
        </div>
      </footer>
    </main>

    <!-- Share / Options Modal -->
    <div v-if="activeModal" class="modal-overlay" @click="closeModal">
      <div class="modal-dialog" @click.stop>
        <div class="modal-header">
          <h3 class="modal-title">{{ modalTitle }}</h3>
          <button class="modal-close-btn" @click="closeModal">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" class="close-icon">
              <line x1="18" y1="6" x2="6" y2="18"></line>
              <line x1="6" y1="6" x2="18" y2="18"></line>
            </svg>
          </button>
        </div>

        <div class="modal-body">
          <div v-if="activeModal === 'share'" class="share-modal-content">
            <div class="share-preview">
              <img src="/assets/avatar.png" alt="Lázaro Vasconcelos " class="share-avatar" />
              <div>
                <div class="share-preview-name">Lázaro Vasconcelos</div>
                <div class="share-preview-url">linktr.ee/lazaaro01r.vasconcelos</div>
              </div>
            </div>

            <div class="share-actions">
              <button class="modal-action-btn primary" @click="copyToClipboard(currentUrl, 'Link do perfil copiado!')">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="btn-icon">
                  <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                  <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                </svg>
                Copiar link do perfil
              </button>

              <button class="modal-action-btn" @click="shareViaLinkedIn">
                <svg viewBox="0 0 24 24" fill="currentColor" class="btn-icon">
                  <path d="M19 3a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h14m-.5 15.5v-5.3a3.26 3.26 0 0 0-3.26-3.26c-.85 0-1.84.52-2.28 1.3v-1.11h-2.79v8.37h2.79v-4.93c0-.77.62-1.4 1.39-1.4a1.4 1.4 0 0 1 1.4 1.4v4.93h2.75M6.46 10.9v8.37H9.2V10.9H6.46M7.83 6.64a1.64 1.64 0 1 0 0 3.28 1.64 1.64 0 0 0 0-3.28"/>
                </svg>
                Compartilhar no LinkedIn
              </button>
            </div>
          </div>

          <div v-else-if="activeModal === 'linkOptions' && selectedLink" class="link-modal-content">
            <p class="link-options-name">{{ selectedLink.title }}</p>
            <div class="share-actions">
              <button class="modal-action-btn primary" @click="copyToClipboard(selectedLink.url, 'Link copiado!')">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="btn-icon">
                  <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                  <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                </svg>
                Copiar link
              </button>
              <a :href="selectedLink.url" target="_blank" rel="noopener noreferrer" class="modal-action-btn link-btn">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="btn-icon">
                  <path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"></path>
                  <polyline points="15 3 21 3 21 9"></polyline>
                  <line x1="10" y1="14" x2="21" y2="3"></line>
                </svg>
                Abrir link diretamente
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Toast Notification -->
    <transition name="toast">
      <div v-if="toastMessage" class="toast-popup">
        {{ toastMessage }}
      </div>
    </transition>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import avatarImg from './assets/avatar.jpg'

const avatarSrc = ref(avatarImg)

// Profile data
const profileData = ref({
  name: 'Lázaro Vasconcelos',
  username: 'lazaaro01.vasc',
  bioLine1: 'Engenheiro de software com 5 anos de experiência |',
  bioLine2: 'Tech Lead   | Transformando ideias em soluções com IA e código.',
  linkedinUrl: 'https://www.linkedin.com/in/lázaro-vasconcelos-87a968287',
  githubUrl: 'https://github.com/lazaaro01'
})

// Links data
const links = ref([
  {
    id: 1,
    title: 'Tech Fortaleza - Eventos de Tecnologia',
    url: 'https://www.techfortaleza.com.br/',
    thumbnail: '/assets/logo.png'
  },
  {
    id: 2,
    title: 'Artigo - Como tomar decisões de arquitetura de software em equipe',
    url: 'https://medium.com/@lazaro13.vascon/como-tomar-decis%C3%B5es-de-arquitetura-de-software-em-equipe-d46f00d8f949',
    thumbnail: '/assets/thumb_trilha_programacao.png'
  }
])

// Bottom pill display state
const showPill = ref(true)

// Modals and Toasts
const activeModal = ref(null)
const selectedLink = ref(null)
const toastMessage = ref('')
let toastTimer = null

const currentUrl = computed(() => {
  return window.location.href || 'https://linktr.ee/lazaaro01.vasc'
})

const modalTitle = computed(() => {
  if (activeModal.value === 'share') return 'Compartilhar perfil'
  if (activeModal.value === 'linkOptions') return 'Opções do link'
  return ''
})

function handleShareProfile() {
  if (navigator.share) {
    navigator.share({
      title: 'Lázaro Vasconcelos | Linktree',
      text: 'Confira os links de Lázaro Vasconcelos no Linktree',
      url: window.location.href
    }).catch(() => {
      activeModal.value = 'share'
    })
  } else {
    activeModal.value = 'share'
  }
}

function openBrandInfo() {
  showToast('Linktree de Lázaro Vasconcelos')
}

function openLinkOptions(link) {
  selectedLink.value = link
  activeModal.value = 'linkOptions'
}

function closeModal() {
  activeModal.value = null
  selectedLink.value = null
}

function copyToClipboard(text, message) {
  if (navigator.clipboard) {
    navigator.clipboard.writeText(text).then(() => {
      showToast(message || 'Copiado para a área de transferência!')
      closeModal()
    }).catch(() => {
      showToast('Falha ao copiar')
    })
  } else {
    showToast('Área de transferência indisponível')
  }
}

function shareViaLinkedIn() {
  const shareUrl = `https://www.linkedin.com/sharing/share-offsite/?url=${encodeURIComponent(window.location.href)}`
  window.open(shareUrl, '_blank')
  closeModal()
}

function showToast(msg) {
  toastMessage.value = msg
  if (toastTimer) clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMessage.value = ''
  }, 2500)
}
</script>

<style scoped>
/* Page Wrapper - Beacons-inspired dark gradient */
.page-wrapper {
  width: 100%;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  background: linear-gradient(145deg, #0c0f17 0%, #131722 35%, #1a1f2e 70%, #0c0f17 100%);
  padding: 0;
  position: relative;
}

.page-wrapper::before {
  content: '';
  position: fixed;
  inset: 0;
  background: 
    radial-gradient(ellipse 80% 50% at 50% -20%, rgba(0, 212, 255, 0.15) 0%, transparent 50%),
    radial-gradient(ellipse 60% 40% at 80% 100%, rgba(124, 58, 237, 0.12) 0%, transparent 50%),
    radial-gradient(ellipse 50% 30% at 10% 80%, rgba(0, 212, 255, 0.08) 0%, transparent 50%);
  pointer-events: none;
  z-index: 0;
}

/* Central Card - Glassmorphism with gradient border */
.linktree-card {
  width: 100%;
  max-width: 720px;
  min-height: 100vh;
  background: 
    linear-gradient(180deg, rgba(19, 23, 34, 0.95) 0%, rgba(12, 15, 23, 0.98) 100%),
    linear-gradient(180deg, #131722 0%, #0c0f17 100%);
  display: flex;
  flex-direction: column;
  position: relative;
  overflow: hidden;
  box-shadow: 
    0 25px 50px -12px rgba(0, 0, 0, 0.5),
    0 0 0 1px rgba(30, 36, 52, 0.5),
    inset 0 1px 0 rgba(255, 255, 255, 0.03);
  border-radius: 0;
  z-index: 1;
}

@media (min-width: 769px) {
  .linktree-card {
    border-radius: 24px;
    margin-top: 32px;
    min-height: calc(100vh - 32px);
    box-shadow: 
      0 25px 50px -12px rgba(0, 0, 0, 0.5),
      0 0 0 1px rgba(30, 36, 52, 0.5),
      inset 0 1px 0 rgba(255, 255, 255, 0.03),
      0 0 60px -10px rgba(0, 212, 255, 0.08);
  }
}

.linktree-card::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.3) 0%, rgba(124, 58, 237, 0.2) 50%, rgba(0, 212, 255, 0.15) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
  z-index: -1;
}

@media (min-width: 769px) {
  .linktree-card {
    border-radius: 36px 36px 0 0;
    margin-top: 32px;
    min-height: calc(100vh - 32px);
  }
}

/* Top Bar: Left Asterisk Button, Stickers, Right Share Button */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 28px 12px 28px;
  position: relative;
  z-index: 2;
}

.icon-btn {
  width: 44px;
  height: 44px;
  border-radius: 14px;
  background: rgba(19, 23, 34, 0.8);
  border: 1px solid rgba(30, 36, 52, 0.8);
  display: flex;
  justify-content: center;
  align-items: center;
  color: #94a3b8;
  cursor: pointer;
  backdrop-filter: blur(10px);
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
  flex-shrink: 0;
}

.icon-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 8px 24px -4px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(0, 212, 255, 0.3);
  background: rgba(19, 23, 34, 0.95);
  border-color: rgba(0, 212, 255, 0.4);
  color: #00d4ff;
}

.icon-btn:active {
  transform: scale(0.97);
}

.star-icon {
  width: 22px;
  height: 22px;
}

.share-icon {
  width: 19px;
  height: 19px;
}

/* Stickers Row */
.stickers-row {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 28px;
  margin-left: 20px;
  margin-right: 20px;
}

.sticker-item {
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1), filter 0.3s ease;
  filter: drop-shadow(0 4px 12px rgba(0, 0, 0, 0.4));
}

.sticker-item:hover {
  transform: translateY(-6px) scale(1.12);
  filter: drop-shadow(0 8px 24px rgba(0, 212, 255, 0.3)) drop-shadow(0 4px 12px rgba(0, 0, 0, 0.5));
}

.sticker-img {
  display: block;
  user-select: none;
  -webkit-user-drag: none;
  transition: filter 0.3s ease;
}

.sticker-item:hover .sticker-img {
  filter: brightness(1.1) contrast(1.05);
}

.sticker-laptop {
  height: 52px;
  width: auto;
}

.sticker-hand {
  height: 54px;
  width: auto;
}

.sticker-folder {
  height: 48px;
  width: auto;
}

.sticker-sunglasses {
  height: 14px;
  width: auto;
}

/* Profile Section */
.profile-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  padding: 20px 28px 16px 28px;
  position: relative;
  z-index: 2;
}

.avatar-wrapper {
  width: 112px;
  height: 112px;
  border-radius: 50%;
  overflow: hidden;
  margin-bottom: 20px;
  box-shadow: 
    0 8px 32px -4px rgba(0, 0, 0, 0.5),
    0 0 0 2px rgba(30, 36, 52, 0.8),
    0 0 40px -8px rgba(0, 212, 255, 0.2);
  background: linear-gradient(135deg, #131722 0%, #0c0f17 100%);
  position: relative;
}

.avatar-wrapper::before {
  content: '';
  position: absolute;
  inset: -2px;
  border-radius: 50%;
  background: linear-gradient(135deg, rgba(0, 212, 255, 0.4) 0%, rgba(124, 58, 237, 0.3) 50%, rgba(0, 212, 255, 0.2) 100%);
  z-index: -1;
  opacity: 0.6;
  filter: blur(4px);
}

.avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.profile-name {
  font-size: 22px;
  font-weight: 700;
  color: #f8fafc;
  letter-spacing: -0.3px;
  margin-bottom: 10px;
  line-height: 1.25;
  background: linear-gradient(135deg, #f8fafc 0%, #94a3b8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.profile-bio {
  font-size: 15px;
  line-height: 1.5;
  color: #94a3b8;
  max-width: 530px;
  font-weight: 400;
  margin-bottom: 18px;
  text-align: center;
}

/* Social Icons (LinkedIn & GitHub) */
.social-links {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 12px;
  margin-top: 4px;
}

.social-icon-link {
  color: #64748b;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: rgba(19, 23, 34, 0.8);
  border: 1px solid rgba(30, 36, 52, 0.8);
  backdrop-filter: blur(10px);
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease, border-color 0.2s ease, color 0.2s ease;
}

.social-icon-link:hover {
  color: #f8fafc;
  background: rgba(19, 23, 34, 0.95);
  border-color: rgba(0, 212, 255, 0.4);
  transform: translateY(-2px) scale(1.05);
  box-shadow: 0 8px 24px -4px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(0, 212, 255, 0.2);
}

.social-icon-link:hover .linkedin-icon {
  color: #0a66c2;
}

.social-icon-link:hover .github-icon {
  color: #f8fafc;
}

.linkedin-icon {
  width: 22px;
  height: 22px;
}

.github-icon {
  width: 22px;
  height: 22px;
}

/* Links List Section */
.links-section {
  display: flex;
  flex-direction: column;
  gap: 14px;
  padding: 24px 28px 48px 28px;
  flex: 1;
  position: relative;
  z-index: 2;
}

.link-card-container {
  width: 100%;
}

.link-card {
  width: 100%;
  min-height: 78px;
  background: rgba(19, 23, 34, 0.7);
  border: 1px solid rgba(30, 36, 52, 0.8);
  border-radius: 16px;
  display: flex;
  align-items: center;
  position: relative;
  text-decoration: none;
  padding: 12px 16px 12px 12px;
  backdrop-filter: blur(10px);
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.link-card:hover {
  transform: translateY(-2px);
  box-shadow: 
    0 12px 32px -8px rgba(0, 0, 0, 0.5),
    0 0 0 1px rgba(0, 212, 255, 0.3),
    0 0 24px -4px rgba(0, 212, 255, 0.1);
  border-color: rgba(0, 212, 255, 0.4);
  background: rgba(19, 23, 34, 0.9);
}

.link-card:active {
  transform: translateY(0) scale(0.99);
}

.link-card::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: 16px;
  background: linear-gradient(90deg, transparent 0%, rgba(0, 212, 255, 0.03) 50%, transparent 100%);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.link-card:hover::before {
  opacity: 1;
}

/* Left Thumbnail */
.thumb-container {
  width: 56px;
  height: 56px;
  border-radius: 10px;
  overflow: hidden;
  flex-shrink: 0;
  background: rgba(12, 15, 23, 0.8);
  border: 1px solid rgba(30, 36, 52, 0.6);
  z-index: 2;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.link-card:hover .thumb-container {
  border-color: rgba(0, 212, 255, 0.3);
  box-shadow: 0 0 16px -4px rgba(0, 212, 255, 0.2);
}

.link-thumb {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.3s ease;
}

.link-card:hover .link-thumb {
  transform: scale(1.03);
}

/* Centered Link Title */
.link-title {
  flex: 1;
  text-align: center;
  font-size: 15.5px;
  font-weight: 600;
  color: #e8edf5;
  padding: 0 44px 0 16px;
  letter-spacing: -0.1px;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.3);
}

/* Three dots button */
.link-options-btn {
  width: 36px;
  height: 36px;
  border-radius: 10px;
  border: none;
  background: rgba(12, 15, 23, 0.6);
  border: 1px solid rgba(30, 36, 52, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #64748b;
  cursor: pointer;
  flex-shrink: 0;
  position: absolute;
  right: 12px;
  z-index: 2;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
  backdrop-filter: blur(10px);
}

.link-options-btn:hover {
  background: rgba(19, 23, 34, 0.9);
  border-color: rgba(0, 212, 255, 0.4);
  color: #00d4ff;
  transform: scale(1.1);
}

.dots-icon {
  width: 18px;
  height: 18px;
}

/* Footer Section with gradient fade */
.footer-container {
  margin-top: auto;
  position: relative;
  background: linear-gradient(to bottom, rgba(12, 15, 23, 0) 0%, rgba(12, 15, 23, 0.3) 25%, rgba(12, 15, 23, 0.8) 60%, #0c0f17 100%);
  padding: 60px 24px 28px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  border-top: 1px solid rgba(30, 36, 52, 0.5);
}

.footer-container::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 60%;
  height: 1px;
  background: linear-gradient(90deg, transparent 0%, rgba(0, 212, 255, 0.3) 50%, transparent 100%);
}

/* Footer Links Row */
.footer-links-nav {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: 6px;
  font-size: 12px;
  font-weight: 500;
}

.footer-links-nav a {
  color: #64748b;
  text-decoration: none;
  transition: opacity 0.15s ease, color 0.15s ease;
  padding: 4px 8px;
  border-radius: 6px;
}

.footer-links-nav a:hover {
  text-decoration: none;
  color: #00d4ff;
  background: rgba(0, 212, 255, 0.1);
}

.bullet {
  color: #334155;
  font-size: 10px;
}

/* Pill Button */
.pill-banner-wrapper {
  margin-top: 4px;
}

.pill-banner {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: linear-gradient(135deg, rgba(19, 23, 34, 0.9) 0%, rgba(12, 15, 23, 0.95) 100%);
  color: #f8fafc;
  border: 1px solid rgba(30, 36, 52, 0.8);
  text-decoration: none;
  font-size: 14px;
  font-weight: 700;
  padding: 10px 20px 10px 24px;
  border-radius: 9999px;
  box-shadow: 
    0 4px 16px -4px rgba(0, 0, 0, 0.4),
    inset 0 1px 0 rgba(255, 255, 255, 0.05);
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
  backdrop-filter: blur(10px);
}

.pill-banner:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 
    0 8px 24px -6px rgba(0, 0, 0, 0.5),
    0 0 0 1px rgba(0, 212, 255, 0.3),
    0 0 20px -4px rgba(0, 212, 255, 0.15),
    inset 0 1px 0 rgba(255, 255, 255, 0.08);
  border-color: rgba(0, 212, 255, 0.4);
  color: #00d4ff;
}

.pill-close-btn {
  background: transparent;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  padding: 2px;
  color: #64748b;
  border-radius: 50%;
  margin-left: 2px;
  transition: background-color 0.15s ease, color 0.15s ease;
}

.pill-close-btn:hover {
  background-color: rgba(30, 36, 52, 0.8);
  color: #f8fafc;
}

.close-icon {
  width: 14px;
  height: 14px;
}

/* Join Bottom Text */
.join-text {
  font-size: 13px;
  font-weight: 500;
  color: #475569;
  text-align: center;
  margin-top: 2px;
  letter-spacing: -0.1px;
}

/* Modal Overlay */
.modal-overlay {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.8);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  padding: 16px;
  animation: fadeIn 0.2s ease;
}

.modal-dialog {
  background: rgba(12, 15, 23, 0.98);
  border: 1px solid rgba(30, 36, 52, 0.8);
  width: 100%;
  max-width: 420px;
  border-radius: 20px;
  padding: 24px;
  box-shadow: 
    0 25px 50px -12px rgba(0, 0, 0, 0.6),
    0 0 0 1px rgba(0, 212, 255, 0.1),
    inset 0 1px 0 rgba(255, 255, 255, 0.03);
  animation: slideUp 0.3s cubic-bezier(0.16, 1, 0.3, 1);
  backdrop-filter: blur(20px);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(30, 36, 52, 0.6);
}

.modal-title {
  font-size: 18px;
  font-weight: 700;
  color: #f8fafc;
  background: linear-gradient(135deg, #f8fafc 0%, #94a3b8 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.modal-close-btn {
  background: rgba(19, 23, 34, 0.8);
  border: 1px solid rgba(30, 36, 52, 0.6);
  width: 32px;
  height: 32px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  color: #64748b;
  transition: background 0.2s ease, border-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
  backdrop-filter: blur(10px);
}

.modal-close-btn:hover {
  background: rgba(19, 23, 34, 0.95);
  border-color: rgba(0, 212, 255, 0.4);
  color: #00d4ff;
  transform: scale(1.05);
}

.share-preview {
  display: flex;
  align-items: center;
  gap: 14px;
  background: rgba(12, 15, 23, 0.8);
  border: 1px solid rgba(30, 36, 52, 0.6);
  border-radius: 14px;
  padding: 14px 16px;
  margin-bottom: 20px;
  backdrop-filter: blur(10px);
}

.share-avatar {
  width: 44px;
  height: 44px;
  border-radius: 50%;
  object-fit: cover;
  border: 2px solid rgba(0, 212, 255, 0.3);
}

.share-preview-name {
  font-weight: 700;
  font-size: 15px;
  color: #f8fafc;
}

.share-preview-url {
  font-size: 13px;
  color: #64748b;
}

.share-actions {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.link-options-name {
  font-size: 15px;
  font-weight: 600;
  color: #e8edf5;
  margin-bottom: 16px;
  text-align: center;
}

.modal-action-btn {
  width: 100%;
  padding: 14px 18px;
  border-radius: 12px;
  font-size: 14.5px;
  font-weight: 600;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  cursor: pointer;
  border: 1px solid rgba(30, 36, 52, 0.8);
  background: rgba(19, 23, 34, 0.8);
  color: #e8edf5;
  text-decoration: none;
  transition: all 0.2s ease;
  backdrop-filter: blur(10px);
}

.modal-action-btn:hover {
  background: rgba(19, 23, 34, 0.95);
  border-color: rgba(0, 212, 255, 0.3);
  color: #f8fafc;
  transform: translateY(-1px);
  box-shadow: 0 4px 16px -4px rgba(0, 0, 0, 0.4);
}

.modal-action-btn.primary {
  background: linear-gradient(135deg, #00d4ff 0%, #7c3aed 100%);
  color: #0c0f17;
  border-color: transparent;
  font-weight: 700;
  box-shadow: 0 4px 16px -4px rgba(0, 212, 255, 0.4);
}

.modal-action-btn.primary:hover {
  box-shadow: 0 8px 24px -4px rgba(0, 212, 255, 0.5), 0 0 0 1px rgba(0, 212, 255, 0.3);
  transform: translateY(-1px) scale(1.01);
}

.modal-action-btn.link-btn {
  background: rgba(12, 15, 23, 0.8);
  border-color: rgba(30, 36, 52, 0.6);
  color: #94a3b8;
}

.modal-action-btn.link-btn:hover {
  border-color: rgba(124, 58, 237, 0.4);
  color: #a78bfa;
  background: rgba(19, 23, 34, 0.95);
}

.btn-icon {
  width: 18px;
  height: 18px;
  flex-shrink: 0;
}

/* Toast popup */
.toast-popup {
  position: fixed;
  bottom: 28px;
  left: 50%;
  transform: translateX(-50%);
  background: rgba(12, 15, 23, 0.98);
  border: 1px solid rgba(30, 36, 52, 0.8);
  color: #e8edf5;
  font-size: 14px;
  font-weight: 500;
  padding: 12px 24px;
  border-radius: 9999px;
  box-shadow: 
    0 8px 24px -4px rgba(0, 0, 0, 0.5),
    0 0 0 1px rgba(0, 212, 255, 0.15);
  z-index: 200;
  pointer-events: none;
  backdrop-filter: blur(20px);
  animation: toastSlideIn 0.3s cubic-bezier(0.16, 1, 0.3, 1);
}

.toast-enter-active,
.toast-leave-active {
  transition: opacity 0.25s ease, transform 0.25s ease;
}

.toast-enter-from,
.toast-leave-to {
  opacity: 0;
  transform: translate(-50%, 15px);
}

@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes slideUp {
  from { opacity: 0; transform: translateY(16px); }
  to { opacity: 1; transform: translateY(0); }
}

@keyframes toastSlideIn {
  from { opacity: 0; transform: translate(-50%, 20px); }
  to { opacity: 1; transform: translate(-50%, 0); }
}

/* Responsiveness adjustments for smaller screens */
@media (max-width: 640px) {
  .top-bar {
    padding: 16px 18px 10px 18px;
  }

  .stickers-row {
    gap: 18px;
    margin-left: 8px;
    margin-right: 8px;
  }

  .sticker-laptop {
    height: 42px;
  }
  .sticker-hand {
    height: 44px;
  }
  .sticker-folder {
    height: 38px;
  }
  .sticker-sunglasses {
    height: 11px;
  }

  .avatar-wrapper {
    width: 96px;
    height: 96px;
    margin-bottom: 16px;
  }

  .profile-section {
    padding: 12px 18px 8px 18px;
  }

  .profile-name {
    font-size: 19px;
  }

  .profile-bio {
    font-size: 13.5px;
  }

  .links-section {
    padding: 16px 18px 36px 18px;
    gap: 14px;
  }

  .link-card {
    min-height: 72px;
  }

  .thumb-container {
    width: 52px;
    height: 52px;
  }

  .link-title {
    font-size: 14px;
    padding: 0 36px 0 10px;
  }

  .footer-links-nav {
    font-size: 11px;
    gap: 4px;
  }

  .join-text {
    font-size: 12.5px;
  }
}
</style>
