<template>
  <div>
    <!-- Área administrativa: menu lateral (computador) / barra rolável (celular) -->
    <div v-if="isAdminArea" class="admin-shell">
      <aside class="sidebar">
        <div class="sidebar__top">
          <NuxtLink to="/admin" class="brand brand--light">
            <span class="brand__logo-wrap"><img src="/logo-verde.png" alt="" class="brand__logo" /></span>
            <span class="brand__text"><small>IC. JARDIM</small><strong>São Judas</strong></span>
          </NuxtLink>
          <button class="icon-btn icon-btn--dark mobile-only" aria-label="Abrir menu" :aria-expanded="menuOpen" @click="menuOpen = true">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M4 7h16M4 12h16M4 17h10" /></svg>
          </button>
        </div>
        <nav class="sidebar__nav" aria-label="Administração">
          <NuxtLink v-for="item in adminNav" :key="item.to" :to="item.to" class="sidebar__link" :class="{ 'is-active': isActive(item.to) }">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" v-html="item.icon" />
            <span>{{ item.label }}</span>
          </NuxtLink>
        </nav>
        <div class="sidebar__footer">
          <NuxtLink to="/" class="sidebar__link sidebar__back">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M15 18l-6-6 6-6" /></svg>
            <span>Ir para a página de respostas</span>
          </NuxtLink>
          <button class="sidebar__link sidebar__logout" @click="logout">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4M16 17l5-5-5-5M21 12H9" /></svg>
            <span>Sair</span>
          </button>
        </div>
      </aside>
      <main class="admin-main">
        <NuxtPage />
      </main>
    </div>

    <!-- Área pública -->
    <template v-else>
      <header class="topbar">
        <NuxtLink to="/" class="brand">
          <img src="/logo-verde.png" alt="" class="brand__logo" />
          <span class="brand__text"><small>IC. JARDIM</small><strong>São Judas</strong></span>
        </NuxtLink>
        <button class="icon-btn topbar__toggle" :aria-expanded="menuOpen" aria-label="Abrir menu" @click="menuOpen = true">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M4 7h16M4 12h16M4 17h10" /></svg>
        </button>
        <nav class="topbar__nav" aria-label="Principal">
          <NuxtLink to="/" @click="menuOpen = false">Responder</NuxtLink>
          <NuxtLink to="/casa-pastoral" @click="menuOpen = false">Casa Pastoral</NuxtLink>
          <NuxtLink to="/organograma" @click="menuOpen = false">Organograma</NuxtLink>
          <NuxtLink to="/admin" class="topbar__admin" @click="menuOpen = false">Administrador</NuxtLink>
        </nav>
      </header>
      <NuxtPage />
    </template>

    <!-- Menu de tela cheia (celular) -->
    <Transition name="fsmenu">
      <div v-if="menuOpen" class="fsmenu" role="dialog" aria-modal="true" aria-label="Menu">
        <div class="fsmenu__head">
          <span class="brand brand--light">
            <span class="brand__logo-wrap"><img src="/logo-verde.png" alt="" class="brand__logo" /></span>
            <span class="brand__text"><small>IC. JARDIM</small><strong>São Judas</strong></span>
          </span>
          <button class="icon-btn icon-btn--dark" aria-label="Fechar menu" @click="menuOpen = false">
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true"><path d="M6 6l12 12M18 6L6 18" /></svg>
          </button>
        </div>

        <nav class="fsmenu__nav" aria-label="Menu">
          <template v-if="isAdminArea">
            <p class="fsmenu__label">Administração</p>
            <NuxtLink v-for="item in adminNav" :key="item.to" :to="item.to" class="fsmenu__link" :class="{ 'is-active': isActive(item.to) }" @click="menuOpen = false">
              <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" v-html="item.icon" />
              <span>{{ item.label }}</span>
            </NuxtLink>
          </template>
          <template v-else>
            <NuxtLink v-for="item in publicNav" :key="item.to" :to="item.to" class="fsmenu__link" :class="{ 'is-active': route.path === item.to }" @click="menuOpen = false">
              <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true" v-html="item.icon" />
              <span>{{ item.label }}</span>
            </NuxtLink>
          </template>
        </nav>

        <div class="fsmenu__foot">
          <template v-if="isAdminArea">
            <NuxtLink to="/" class="btn btn--gold btn--block btn--lg" @click="menuOpen = false">Ir para a página de respostas</NuxtLink>
            <button class="btn btn--block btn--lg fsmenu__logout" @click="logout">Sair da conta</button>
          </template>
          <NuxtLink v-else to="/admin" class="btn btn--gold btn--block btn--lg" @click="menuOpen = false">Área do administrador</NuxtLink>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup lang="ts">
const route = useRoute();
const menuOpen = ref(false);

const isAdminArea = computed(() => route.path.startsWith("/admin") && !route.path.startsWith("/admin/login"));

const adminNav = [
  { to: "/admin", label: "Painel", icon: '<rect x="3" y="3" width="7" height="9" rx="1.5"/><rect x="14" y="3" width="7" height="5" rx="1.5"/><rect x="14" y="12" width="7" height="9" rx="1.5"/><rect x="3" y="16" width="7" height="5" rx="1.5"/>' },
  { to: "/admin/dashboard", label: "Dashboard", icon: '<path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/>' },
  { to: "/admin/celebrations", label: "Celebrações", icon: '<rect x="3" y="5" width="18" height="16" rx="2"/><path d="M8 3v4M16 3v4M3 10h18"/>' },
  { to: "/admin/ministries", label: "Ministérios", icon: '<circle cx="9" cy="8" r="3"/><path d="M3 20c0-3.3 2.7-6 6-6s6 2.7 6 6M16 4a3 3 0 0 1 0 6M18 14c2 .6 3 3 3 6"/>' },
  { to: "/admin/pastoral", label: "Casa Pastoral", icon: '<path d="M3 11l9-7 9 7v9a1 1 0 0 1-1 1h-5v-6h-6v6H4a1 1 0 0 1-1-1z"/>' },
  { to: "/admin/organograma", label: "Organograma", icon: '<rect x="9" y="3" width="6" height="5" rx="1"/><rect x="3" y="16" width="6" height="5" rx="1"/><rect x="15" y="16" width="6" height="5" rx="1"/><path d="M12 8v4M6 16v-4h12v4"/>' },
];

const publicNav = [
  { to: "/", label: "Responder", icon: '<path d="M14 3H6a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V9z"/><path d="M14 3v6h6M8 13h8M8 17h5"/>' },
  { to: "/casa-pastoral", label: "Casa Pastoral", icon: '<path d="M3 11l9-7 9 7v9a1 1 0 0 1-1 1h-5v-6h-6v6H4a1 1 0 0 1-1-1z"/>' },
  { to: "/organograma", label: "Organograma", icon: '<rect x="9" y="3" width="6" height="5" rx="1"/><rect x="3" y="16" width="6" height="5" rx="1"/><rect x="15" y="16" width="6" height="5" rx="1"/><path d="M12 8v4M6 16v-4h12v4"/>' },
];

// trava a rolagem da página enquanto o menu está aberto
watch(menuOpen, (open) => {
  if (import.meta.client) document.body.style.overflow = open ? "hidden" : "";
});

function isActive(path: string) {
  if (path === "/admin") return route.path === "/admin" || route.path.startsWith("/admin/status") || route.path.startsWith("/admin/report");
  return route.path.startsWith(path);
}

watch(() => route.path, () => (menuOpen.value = false));

const supabase = useSupabaseClient();
async function logout() {
  menuOpen.value = false;
  await supabase.auth.signOut();
  await navigateTo("/admin/login");
}
</script>

<style>
/* ===== Menu do celular em tela cheia (estilos ficam aqui no app.vue) ===== */
@media (max-width: 720px) {
  .topbar .topbar__nav,
  .topbar .topbar__nav.is-open { display: none !important; }
}
@media (max-width: 900px) {
  .admin-shell .sidebar { padding: 12px 16px; }
  .admin-shell .sidebar .sidebar__nav,
  .admin-shell .sidebar .sidebar__footer { display: none !important; }
}
.sidebar__top { display: flex; align-items: center; justify-content: space-between; gap: 12px; }
.mobile-only { display: none !important; }
@media (max-width: 900px) { .mobile-only { display: inline-flex !important; } }
.icon-btn--dark { background: rgba(255, 255, 255, 0.1); border-color: rgba(255, 255, 255, 0.18); color: #fff; }
.fsmenu {
  position: fixed; inset: 0; z-index: 100;
  background: var(--green-900); color: #fff;
  display: flex; flex-direction: column;
  padding: max(16px, env(safe-area-inset-top)) 20px max(20px, env(safe-area-inset-bottom));
  overflow-y: auto;
}
.fsmenu__head { display: flex; align-items: center; justify-content: space-between; margin-bottom: 24px; }
.fsmenu__nav { display: flex; flex-direction: column; gap: 6px; flex: 1; }
.fsmenu__label { font-size: 0.72rem; font-weight: 800; letter-spacing: 0.8px; text-transform: uppercase; color: var(--green-300); margin: 0 0 6px 4px; }
.fsmenu__link {
  display: flex; align-items: center; gap: 14px;
  padding: 16px 14px; border-radius: 14px; min-height: 56px;
  color: #e3f1ec; text-decoration: none; font-size: 1.1rem; font-weight: 700;
}
.fsmenu__link:hover { background: rgba(255, 255, 255, 0.06); }
.fsmenu__link.is-active { background: var(--green-700); color: #fff; }
.fsmenu__foot { display: flex; flex-direction: column; gap: 10px; margin-top: 24px; }
.fsmenu__foot .btn { text-decoration: none; }
.fsmenu__logout { background: transparent; color: #fff; border: 1px solid rgba(255, 255, 255, 0.3); }
.fsmenu-enter-active, .fsmenu-leave-active { transition: opacity 0.18s ease, transform 0.18s ease; }
.fsmenu-enter-from, .fsmenu-leave-to { opacity: 0; transform: translateY(-8px); }
</style>
