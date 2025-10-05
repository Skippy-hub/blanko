<template>
    <section class="template" id="template">
        <div class="template__container container">
            <div class="template__content">
                <h1 class="template__content-title">Blanko template</h1>
                <p class="template__content-description">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Odio mauris porttitor amet volutpat.</p>
                <div class="template__content-buttons">
                    <button class="template__content-button btn">Purchase template</button>
                    <button class="template__content-button template__content-btn--bgcolor btn">Other templates</button>
                </div>
            </div>
            <img class="template__img" src="../assets/icons/template-img.png" alt="">
        </div>
    </section>
</template>

<style lang="scss" scoped>
    .template{
        background: #FF7143;

        @media (max-width: 979px) {
            padding: 5rem 0;
        }

        @media (max-width: 767px) {
            padding: 2.5rem 0;
        }

        &__container{
            display: flex;
            justify-content: space-between;
            gap: 1rem;
            align-items: center;

            @media (max-width: 1200px) {
                justify-content: space-around;
            }
        }

        &__content{
            max-width: 39.5rem;
            width: 100%;
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
            text-align: center;

            @media (max-width: 1200px) {
                max-width: 34rem;
            }

            @media (max-width: 767px) {
                max-width: 20rem;
            }

            &-title{
                font-size: 4.5rem;
                line-height: 100%;

                @media (max-width: 1200px) {
                    font-size: 3.5rem;
                }

                @media (max-width: 767px) {
                    font-size: 2.5rem;
                }

                @media (max-width: 480px) {
                    font-size: 1.5rem;
                }
            }

            &-description{
                font-size: 1.125rem;
                line-height: 150%;

                @media (max-width: 1200px) {
                    font-size: 1rem;
                }
            }

            &-buttons{
                display: flex;
                gap: 0.5rem;
                max-width: 27.625rem;
                width: 100%;
                margin: 0 auto;

                @media (max-width: 767px) {
                    max-width: 18rem;
                }

                @media (max-width: 480px) {
                    flex-direction: column;
                    max-width: 12rem;
                }
            }

            &-button{
                padding: 1.25rem 2rem;
                font-size: 1.125rem;
                line-height: 150%;
                font-weight: 700;
                color: #fff;
                background: #000;
                border-radius: 0.375rem;
                white-space: nowrap;

                @media (max-width: 1200px) {
                    padding: 0.75rem 1.5rem;
                }

                @media (max-width: 767px) {
                    font-size: 0.75rem;
                    line-height: 100%;
                    padding: 0.5rem 1rem;
                }

                @media (max-width: 480px) {
                    padding: 1rem;
                }
            }

            &-btn--bgcolor{
                background: #fff;
                color: #000;
            }
        }

        &__img{
            max-width: 26rem;
            width: 100%;

            @media (max-width: 1200px) {
                max-width: 15rem;
            }

            @media (max-width: 979px) {
                display: none;
            }
        }
    }
</style>