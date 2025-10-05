<script setup>
    import { ref } from 'vue';
    import OptionsCard from './OptionsCard.vue';
    import cardSpeed from '../assets/icons/speed.svg';
    import cardDesign from '../assets/icons/design.svg';
    import cardModularity from '../assets/icons/modularity.svg';

    const cards = ref([
        {
            id: 1,
            image: cardSpeed,
            title: "Speed",
            description: "Open a commercial-grade current account from anywhere",
        },
        {
            id: 2,
            image: cardDesign,
            title: "Design",
            description: "Open a commercial-grade current account from anywhere",
        },
        {
            id: 3,
            image: cardModularity,
            title: "Modularity",
            description: "Open a commercial-grade current account from anywhere",
        },
    ]);
</script>

<template>
    <section class="options">
        <div class="container">
            <div class="options__cards">
                <OptionsCard
                    v-for="card in cards" :key="card.id"
                    :image="card.image" :title="card.title" :description="card.description"
                />
            </div>
        </div>
    </section>
</template>

<style lang="scss" scoped>
    .options{
        padding: 5rem 0;

        &__cards{
            display: flex;
            justify-content: space-between;
            gap: 1rem;

            @media (max-width: 979px) {
                flex-direction: column;
                align-items: center;
            }
        }
    }
</style>