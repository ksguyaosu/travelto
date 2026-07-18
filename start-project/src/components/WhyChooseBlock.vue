<script>
import WhyChooseCard from './WhyChooseCard.vue';


    export default {
        components: {WhyChooseCard},
    }

</script>

<template>
    <div class="whyChooseContainer">
        <h1>Почему Стоит выбрать Именно Эти Паломнические Туры</h1>
        <p>Что отличает наши путешествия от других</p>
        <WhyChooseCard />
    </div>
</template>

<style scoped>

    .whyChooseContainer {
        padding-top: 6vh;
        padding-bottom: 6vh;
        background: #FEF7ED;
        background: linear-gradient(90deg, rgba(254, 247, 237, 1) 0%, rgba(241, 253, 244, 1) 50%, rgba(238, 247, 254, 1) 100%);
    }
    .whyChooseContainer h1 {
        font-weight: 700;
    }
    .whyChooseContainer p {
        margin-top: 15px;        
    }

</style>