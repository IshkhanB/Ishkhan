<template>
  <section class="hero">
    <div class="hero-content">
      <h1 class="hero-title">
        Привет, я <span class="text-accent">{{ name }}</span>
      </h1>
      <TypingAnimation 
        :strings="titles" 
        class="hero-subtitle" 
      />
      <p class="hero-description">{{ description }}</p>
      <div class="hero-actions">
        <Button 
          variant="primary" 
          @click="scrollToSection('works')"
        >
          Смотреть работы
        </Button>
        <Button 
          variant="outline" 
          @click="scrollToSection('contact')"
        >
          Связаться со мной
        </Button>
      </div>
    </div>
    <div class="hero-visual">
      <slot name="visual">
        <img 
          :src="image" 
          :alt="name" 
          class="hero-image"
        >
      </slot>
    </div>
  </section>
</template>

<script setup lang="ts">
interface Props {
  name: string;
  titles: string[];
  description: string;
  image?: string;
}

const props = withDefaults(defineProps<Props>(), {
  image: '/images/avatar.jpg'
});

const scrollToSection = (sectionId: string) => {
  const section = document.getElementById(sectionId);
  section?.scrollIntoView({ behavior: 'smooth' });
};
</script>

<style scoped>
.hero {
  @apply min-h-screen flex items-center justify-between px-6 py-12;
}

.hero-content {
  @apply max-w-2xl;
}

.hero-title {
  @apply text-5xl md:text-6xl font-bold mb-4;
}

.hero-subtitle {
  @apply text-2xl md:text-3xl text-gray-600 mb-6;
}

.hero-description {
  @apply text-lg text-gray-500 mb-8;
}

.hero-actions {
  @apply flex gap-4;
}

.hero-visual {
  @apply hidden lg:block;
}

.hero-image {
  @apply w-80 h-80 rounded-full object-cover;
}
</style>