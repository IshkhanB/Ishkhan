<template>
  <HederComp></HederComp>
</template>

<script setup lang="ts">
import { HederComp } from '#components';



// const {data} = await useFetch(`/api/product`)
// const products = ref(data.value?.products)
const reviewsStore = useReviews()
const deliveryStore = useDelivery()
</script>