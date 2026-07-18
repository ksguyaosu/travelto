<script>
    import InformationQuestions from './InformationQuestions.vue';

    export default {
        components: {InformationQuestions},

        data () {
            return {
                questions: [
                    {
                        title: 'What fitness level is required?',
                        desc: 'Our tours are designed for various fitness levels. While some routes involve walking and elevation changes, we offer alternatives and pace options. Most participants are in their 50s-70s, and we accommodate different abilities.',
                        id: 0
                    },
                    {
                        title: 'What fitness level is required?',
                        desc: 'Our tours are designed for various fitness levels. While some routes involve walking and elevation changes, we offer alternatives and pace options. Most participants are in their 50s-70s, and we accommodate different abilities.',
                        id: 1
                    }
                ]
            }
        }
    }


</script>
<template>
    <div class="practicalInformationContainer">
        <h1>Полезная информация</h1>
        <p>Часто задаваемые вопросы о наших паломнических турах</p>
        <InformationQuestions :item="questions" />
    </div>
</template>

<style>

</style>