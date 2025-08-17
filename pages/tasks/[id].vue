<script setup lang="ts">
const route = useRoute();
const id = route.params.id;
const {
  data: task,
  error,
  status,
} = await useFetch(`/api/tasks/${id}`, {
  lazy: true,
});

if (error.value) {
  console.error(error.value);
}
</script>

<template>
  <div>
    <article v-if="status === 'pending'" aria-busy="true" />
    <article v-else-if="error" class="error">
      {{ error.statusMessage }}
    </article>
    <div v-else-if="task">
      <article>
        {{ task.title }}
      </article>
    </div>
  </div>
</template>
