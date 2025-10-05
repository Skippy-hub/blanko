<script setup>
    const props = defineProps({
        image: String,
        title: String,
        author: String,
        company: String,
    });
</script>

<template>
    <div class="card">
        <img class="card__img" :src="props.image" alt="">
        <h3 class="card__title">{{ props.title }}</h3>
        <div class="cadr__author">
            <p class="card__author-name">{{ props.author }}</p>
            <p class="card__author-company">{{ props.company }}</p>
        </div>
    </div>
</template>

<style lang="scss" scoped>
    *{
        color: #fff;
    }

    .card{
        text-align: center;
        display: flex;
        flex-direction: column;
        gap: 2.5rem;
        align-items: center;

        &__img{
            max-width: 6.25rem;
            width: 100%;

            @media (max-width: 767px) {
                max-width: 5rem;
            }
        }

        &__title{
            font-weight: 400;
            font-size: 2.5rem;
            line-height: 120%;

            @media (max-width: 979px) {
                font-size: 1.5rem;
            }

            @media (max-width: 767px) {
                font-size: 1rem;
            }
        }

        &__author{


            &-name{
                font-weight: 700;
                font-size: 1.125rem;
                line-height: 150%;

                @media (max-width: 979px) {
                    font-size: 0.85rem;
                }
            }

            &-company{
                font-weight: 400;
                font-size: 1rem;
                line-height: 150%;
                color: rgba($color: #fff, $alpha: 0.7);

                @media (max-width: 979px) {
                    font-size: 0.75rem;
                }
            }
        }
    }
</style>