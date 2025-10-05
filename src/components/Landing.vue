<script setup>
    import { ref } from 'vue';
    import img1 from '../assets/icons/landing-one.jpg';
    import img2 from '../assets/icons/landing-two.jpg';
    import img3 from '../assets/icons/landing-three.jpg';
    import img4 from '../assets/icons/landing-four.jpg';
    import LandingCard from './LandingCard.vue';

    const cards = ref([
        {
            id: 1,
            image: img1,
            title: "Landing one",
        },
        {
            id: 2,
            image: img2,
            title: "Landing two",
        },
        {
            id: 3,
            image: img3,
            title: "Landing three",
        },
        {
            id: 4,
            image: img4,
            title: "Landing four",
        },
    ]);
</script>

<template>
    <section class="landing" id="landing">
        <div class="container">
            <h2 class="landing__title">Landing pages</h2>
            <div class="landing__pages">
                <LandingCard
                    v-for="card in cards" :key="card.id"
                    :image="card.image" :title="card.title"
                />
            </div>
        </div>
    </section>
</template>

<style lang="scss" scoped>
    .landing{
        padding: 6.25rem;

        @media (max-width: 767px) {
            padding: 4rem;
        }

        &__title{
            font-size: 2.5rem;
            font-weight: 700;
            line-height: 120%;
            margin-bottom: 1.5625rem;

            @media (max-width: 767px) {
                text-align: center;
                font-size: 1.5rem;   
            }
        }

        &__pages{
            display: grid;
            grid-template-columns: repeat(3, auto);
            gap: 1rem;
            width: 100%;
            align-items: center;

            @media (max-width: 1200px) {
                grid-template-columns: repeat(2, auto);
            }

            @media (max-width: 767px) {
                grid-template-columns: auto;
            }
        }
    }
</style>