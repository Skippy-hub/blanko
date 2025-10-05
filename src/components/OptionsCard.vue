<script setup>
    const props = defineProps({
        image: String,
        title: String,
        description: String,
    });
</script>

<template>
    <div class="card">
        <img class="card__img" :src="props.image" alt="">
        <div class="card__content">
            <h3 class="card__content-title">{{ props.title }}</h3>
            <p class="card__content-description">{{ props.description }}</p>
        </div>
    </div>
</template>

<style lang="scss" scoped>
    .card{
        max-width: 26rem;
        width: 100%;
        display: flex;
        gap: 1.5rem;

        @media (max-width: 979px) {
            max-width: 35rem;
        }

        @media (max-width: 767px) {
            max-width: 25rem;
        }

        
        &__img{
            width: 6.25rem;
            background: #FDE7DA;
            padding: 1.625rem;
            
            @media (max-width: 1200px) {
                width: 5.25rem;
            }

            @media (max-width: 979px) {
                max-width: 6.25rem;
            }

            @media (max-width: 767px) {
                max-width: 5rem;
            }
        }

        &__content{
            display: flex;
            flex-direction: column;
            gap: 0.8125rem;

            &-title{
                font-size: 1.5rem;
                line-height: 133%;
                font-weight: 700;

                @media (max-width: 1200px) {
                    font-size: 1.25rem;
                }

                @media (max-width: 979px) {
                    font-size: 1.5rem;
                }

                @media (max-width: 767px) {
                    font-size: 1rem;
                }
            }

            &-description{
                font-size: 1rem;
                font-weight: 400;
                line-height: 150%;
            
                @media (max-width: 1200px) {
                    font-size: 0.75rem;
                }

                @media (max-width: 979px) {
                    font-size: 1rem;
                }

                @media (max-width: 767px) {
                    font-size: 0.75rem;
                }
            }
        }
    }
</style>