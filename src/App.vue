<script setup>

</script>

<template>
  <div class="min-h-screen bg-gradient-to-br from-blue-400 to-purple-600 flex items-center justify-center">
    <div class="bg-white rounded-lg shadow-xl p-8 max-w-md w-full mx-4">
      <h1 class="text-3xl font-bold text-gray-800 mb-4 text-center">
        Tailwind CSS Test
      </h1>
      <p class="text-gray-600 mb-6 text-center">
        If you can see this styled content, Tailwind CSS is working perfectly!
      </p>
      <div class="space-y-4">
        <button class="w-full bg-blue-500 hover:bg-blue-600 text-white font-semibold py-2 px-4 rounded-lg transition-colors duration-200">
          Primary Button
        </button>
        <button class="w-full bg-gray-200 hover:bg-gray-300 text-gray-800 font-semibold py-2 px-4 rounded-lg transition-colors duration-200">
          Secondary Button
        </button>
      </div>
      <div class="mt-6 p-4 bg-green-100 border-l-4 border-green-500 text-green-700">
        <p class="font-semibold">Success!</p>
        <p class="text-sm">Tailwind CSS is configured and working properly.</p>
      </div>
    </div>
  </div>
</template>

<style scoped>

</style>
