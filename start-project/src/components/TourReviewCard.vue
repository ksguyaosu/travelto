<script>
    export default {
        props: ['item']
    }
</script>

<template>
    <div class="cardWrapper" >
        <div class="reviewCardContainer" v-for="item in item">
            <p class="descText"> {{ item.desc }} </p>
            <h1>{{ item.user }}</h1>
            <p class="locationText">{{ item.location }}</p>
        </div>
    </div>
    
</template>

<style scoped>
    .cardWrapper {
        display: grid;
        grid-template-columns: 35vw 35vw ;
        gap: 35px;
    }
    .reviewCardContainer {
        display: block;
        text-align: start;
        width: 35vw;
        margin-top: 25px;
        border: 2px solid #DCDEE7;
        border-left: 5px solid #ED3727;
        border-radius: 5px;
        padding: 15px;
        background: #fff;
    }
    .reviewCardContainer h1 {
        font-size: 1em;
        font-weight: 500;
        margin-top: 8px;
    }
    .descText {
        font-style: italic;
    }
    .locationText {
        font-size: 0.7em;
    }
</style>