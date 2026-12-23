<script setup>
import { ref } from 'vue'

defineEmits(['back'])

const selectedProduct = ref(null)
const products = [
  { id: 'core-tee', name: 'Core Tee', category: 'Apparel', price: 'Price placeholder', art: 'tee', image: '/img/GT.png', description: 'The Core Tee, presented in its final supplied artwork. Final sizing, garment details, and inventory remain placeholders until launch.' },
  { id: 'state-hoodie', name: 'State Hoodie', category: 'Outerwear', price: 'Price placeholder', art: 'hoodie', image: '/img/HOOD.png', description: 'The State Hoodie, presented with the supplied product artwork. Final sizing, garment details, and availability remain placeholders.' },
  { id: 'signal-cap', name: 'Signal Cap', category: 'Accessories', price: 'Price placeholder', art: 'cap', image: '/img/CAP.png', description: 'The Signal Cap, presented with the supplied product artwork. Final sizing and availability remain placeholders.' },
  { id: 'white-tee', name: 'White Tee', category: 'Apparel', price: 'Price placeholder', art: 'tee', image: '/img/OT.png', description: 'The White Tee, presented with the supplied product artwork. Final sizing, garment details, and inventory remain placeholders until launch.' },
]

function closeProduct() {
  selectedProduct.value = null
}
</script>

<template>
  <div class="trillion-store">
    <header class="trillion-header">
      <button class="trillion-wordmark" type="button" @click="$emit('back')">TRILLION <span>®</span></button>
      <nav aria-label="Trillion merchandise navigation">
        <button type="button" @click="$emit('back')">BACK TO STARPITCHEE</button>
        <a href="#trillion-collection">COLLECTION</a>
      </nav>
    </header>

    <main>
      <section class="trillion-hero">
        <div class="trillion-hero-copy">
          <span class="trillion-kicker">OFFICIAL GOODS / 2026</span>
          <h1>WEAR THE<br><em>VISION.</em></h1>
          <p>TRILLION creates a focused streetwear extension of the Starpitchee universe.</p>
          <a href="#trillion-collection" class="trillion-cta">SHOP THE CONCEPT <b>↓</b></a>
        </div>
        <div class="trillion-hero-art" aria-label="TRILLION campaign portrait">
          <div class="trillion-signal">T</div>
          <img src="/img/MODS.png" alt="Starpitchee model wearing TRILLION campaign merchandise">
          <div class="trillion-hero-label">LIMITLESS / SIGNAL / 001</div>
        </div>
      </section>

      <section id="trillion-collection" class="trillion-collection">
        <div class="trillion-section-heading">
          <div><span>COLLECTION / 001</span><h2>THE FIRST DROP</h2></div>
          <p>Product concepts shown as launch placeholders.</p>
        </div>
        <div class="trillion-grid">
          <button
            v-for="product in products"
            :key="product.id"
            class="trillion-product-card"
            type="button"
            :aria-label="`View details for ${product.name}`"
            @click="selectedProduct = product"
          >
            <div class="trillion-product-art" :class="`trillion-art-${product.art}`">
              <img class="trillion-product-image" :src="product.image" :alt="product.name" loading="lazy">
              <small>{{ product.category }}</small>
            </div>
            <div class="trillion-product-meta">
              <div><h3>{{ product.name }}</h3><span>{{ product.category }}</span></div>
              <b>{{ product.price }}</b>
            </div>
          </button>
        </div>
      </section>

      <section class="trillion-inquiry">
        <span>PRODUCT / WHOLESALE / COLLABORATION</span>
        <h2>BUILD THE NEXT<br><em>TRILLION DROP.</em></h2>
        <a href="mailto:starstarmgmt@gmail.com?subject=TRILLION%20merchandise%20inquiry">SEND A MERCH INQUIRY <b>↗</b></a>
      </section>
    </main>

    <footer class="trillion-footer">
      <button type="button" @click="$emit('back')">RETURN TO STARPITCHEE</button>
      <span>TRILLION · 2026</span>
      <a href="mailto:starstarmgmt@gmail.com">starstarmgmt@gmail.com</a>
    </footer>

    <Transition name="trillion-detail">
      <div v-if="selectedProduct" class="trillion-detail-backdrop" role="dialog" aria-modal="true" :aria-label="`${selectedProduct.name} details`" @click.self="closeProduct">
        <article class="trillion-detail-panel">
          <button class="trillion-detail-close" type="button" aria-label="Close product details" @click="closeProduct">×</button>
          <div class="trillion-detail-art" :class="`trillion-art-${selectedProduct.art}`">
            <img class="trillion-detail-image" :src="selectedProduct.image" :alt="selectedProduct.name">
          </div>
          <div class="trillion-detail-copy">
            <span>{{ selectedProduct.category }} / Concept</span>
            <h2>{{ selectedProduct.name }}</h2>
            <p>{{ selectedProduct.description }}</p>
            <strong>{{ selectedProduct.price }}</strong>
            <a :href="`mailto:starstarmgmt@gmail.com?subject=${encodeURIComponent('TRILLION inquiry — ' + selectedProduct.name)}`">INQUIRE ABOUT THIS ITEM <b>↗</b></a>
          </div>
        </article>
      </div>
    </Transition>
  </div>
</template>
