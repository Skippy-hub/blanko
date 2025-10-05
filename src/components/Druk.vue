<script>
    import {Navigation, Pagination} from 'swiper/modules';
    import { Swiper, SwiperSlide } from 'swiper/vue';

    import 'swiper/css';
    import 'swiper/css/navigation';
    import 'swiper/css/pagination';

    // const swiper = new Swiper('.swiper',{
    //     modules: [Navigation, Pagination],
    //     pagination: {
    //         el: 'swiper-pagination',
    //         clickable: true,
    //     }
    // });

    export default {
        components: {
            Swiper,
            SwiperSlide,
        },
        setup() {
            return {
                modules: [Navigation, Pagination],
                // navigation: {
                //     nextEl: '.swiper-button-next',
                //     prevEl: '.swiper-button-prev',
                // }
            };
        },
    };
</script>

<script setup>
    import { ref } from 'vue';
    import img from '../assets/icons/druk.svg';
    import DrukCard from './DrukCard.vue';

    const cards = ref([
        {
            id: 1,
            image: img,
            title: "“Join a community of industry leading professionals. Join a community of industry leading professionals.“",
            author: "Laura Paula",
            company: "Director @Company",
        },
        {
            id: 2,
            image: img,
            title: "“Join a community of industry leading professionals. Join a community of industry leading professionals.“",
            author: "Laura Paula",
            company: "Director @Company",
        },
    ]);
</script>

<template>
    <section class="druk">
        <swiper class="swiper"
            :modules="modules"
            navigation
            :pagination="{ clickable: true }"
            :slides-per-view="1"
            :space-between="50"
        >
            <swiper-slide class="swiper__slide"
            v-for="card in cards" :key="id"
            >
                <DrukCard class="swiper__slide-container"
                    :image="card.image" :title="card.title" :author="card.author" :company="card.company"
                />
            </swiper-slide>
            <!-- <div class="swiper-pagination"></div> -->
            <!-- <div class="swiper-button-prev"></div>
            <div class="swiper-button-next"></div> -->
        </swiper>
    </section>
</template>

<style lang="scss" scoped>
    .druk{
        background: #000;
    }

    .swiper{
        // max-width: 38.125rem;
        max-width: 80rem;
        width: 100%;
        padding: 6.25rem 0;

        @media (max-width: 767px) {
            padding: 4rem 0;
        }
        
        &__slide{
            color: #fff;

            &-container{
                margin: 0 auto;
                max-width: 38.125rem;
                width: 100%;

                @media (max-width: 979px) {
                    max-width: 30rem;
                }

                @media (max-width: 767px) {
                    max-width: 20rem;
                }
            }
        }

        .swiper-pagination{
            width: 20px;
            height: 20px;
            background: #fff;
            bottom: 0%;
            left: 50%;
            transform: translateX(-50%);
        }
    }

    .swiper-button-next::after,
    swiper-button-prev::after{
        color: #fff;
        font-size: 80px;
    }
</style>