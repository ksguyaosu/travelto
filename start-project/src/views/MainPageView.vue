<script>
   
    import TourCard from '@/components/TourCard.vue';
    import Banner from '../components/Banner.vue';
    import WhyChooseBlock from '@/components/WhyChooseBlock.vue';
    import TourPlansBlock from '@/components/TourPlansBlock.vue';
    import TourReviewsBlock from '@/components/TourReviewsBlock.vue';
    import Footer from '@/components/Footer.vue';


    export default {
        components: {Banner, TourCard, WhyChooseBlock, TourPlansBlock, TourReviewsBlock, Footer},
        data () {
            return {
                item: [                
                    {
                        title: 'Foo',
                        desc: 'Bar',
                        date: new Date()
                    },
                    {
                        title: 'Foo1',
                        desc: 'Bar1'
                    },
                    {
                        title: 'Foo2',
                        desc: 'Bar2'
                    },
                    {
                        title: 'Foo3',
                        desc: 'Bar3'
                    }
                ]
            }
        },
        filters: {
            formatDate() {
                return new Date().toLocaleDateString();
            }
        }
    }
    

</script>

<template>

    <Banner />
    
    <div class="tourBlock">
        <h1>Популярные маршруты паломничества</h1>
        <p>Тщательно продуманные путешествия по самым священным и преображающим местам Азии</p>
        <TourCard :item="item" />
    </div>
    <WhyChooseBlock />
    <TourPlansBlock />
    <TourReviewsBlock />
    <Footer />
</template>

<style scoped>
    * {
        display: flex;
        flex-direction: column;
        align-items: center;
        text-align: center;
    }
    .tourBlock {
        padding-top: 6vh;
        padding-bottom: 6vh;
        background: #EFF6FE;
        background: linear-gradient(90deg, rgba(239, 246, 254, 1) 0%, rgba(252, 246, 239, 1) 50%, rgba(252, 246, 239, 1) 100%);
    }
    .tourBlock h1 {
        font-weight: 700;
    }
</style>