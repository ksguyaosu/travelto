<script>
import TourReviewCard from './TourReviewCard.vue';

export default {
    components: {TourReviewCard},
    data () {
        return {
            item: [
                {
                    desc: '"Это паломничество изменило мой взгляд на жизнь. Гиды были знающими, уважительными и искренне увлеченными посещением этих священных мест".',
                    user: 'Sarah Mitchell',
                    location: 'California, USA'
                },
                {
                    desc: '"Незабываемое путешествие по одним из самых духовных мест Азии. В маршруте идеально сочетались исследования и размышления".',
                    user: 'David Chen',
                    location: 'Singapore'
                },
                {
                    desc: '"В свои 68 лет я нервничал из-за физических нагрузок, но команда позаботилась о том, чтобы я мог полноценно участвовать в соревнованиях в своем собственном темпе. Это действительно преобразило меня".',
                    user: "Margaret O'Brien",
                    location: 'Dublin, Ireland'
                },
                {
                    desc: '"Возвращение к своим корням во время этого паломничества с гидом было очень значимым. Знание местных особенностей и уважение к культуре были исключительными".',
                    user: 'Alex Kumar',
                    location: 'India'
                }
            ]
                
            
        }
    }
}


</script>

<template>
    <div class="tourReviewsContainer">
        <h1>Мнение клиентов</h1>
        <p>Узнайте что говорят те, кто прошел по этим священным тропам</p>
        <TourReviewCard :item="item" />
    </div>
</template>

<style>
    .tourReviewsContainer {
        padding-top: 6vh;
        padding-bottom: 6vh;
        background: #EEF7FE;
        background: linear-gradient(90deg, rgba(238, 247, 254, 1) 0%, rgba(241, 253, 242, 1) 50%, rgba(255, 246, 236, 1) 100%);
    }
    .tourReviewsContainer h1 {
        font-weight: 700;
    }
</style>