<script setup>
    const props = defineProps({
        image: String,
        title: String,
    });
</script>

<template>
    <div class="card">
        <img class="card__img" :src="props.image" alt="">
        <h3 class="card__title">{{ props.title }}</h3>
    </div>
</template>

<style lang="scss" scoped>
    .card{
        max-width: 26rem;
        width: 100%;
        border: 1px solid rgba($color: #000000, $alpha: 0.16);
        border-radius: 0.375rem;

        &__img{
            width: 100%;
            background: #000;
            padding: 2.5rem;
            padding-bottom: 0;
        }

        &__title{
            font-size: 1.25rem;
            font-weight: 700;
            line-height: 140%;
            padding: 1.5rem 2rem;
        }
    }
</style>