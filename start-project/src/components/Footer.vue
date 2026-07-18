<template>
    <div class="footerContainer">

        <div class="footerWrapper">
            <div class="titleBlock">
                <h1>Travel to Shambala</h1>
                <p>Тщательно организованные паломнические туры по самым священным и преображающим местам Азии.</p>
            </div>
            
            <div class="socialsBlock">
                <h1>Социальные сети</h1>
                <div class="iconsWrapper">
                    <!-- <div class="icon">
                        <a href=""><img src="../assets/instagram.webp" alt=""></a>
                    </div>
                    <div class="icon">
                        <a href=""><img src="../assets/telegram.png" alt=""></a>
                    </div> -->
                    <div class="icon">
                        <a href="https://vk.ru/traveltoshambala" target="_blank"><img src="../assets/vk.png" alt="" ></a>    
                    </div>
                    
                    
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
    .footerContainer {
        background: #F5E4DF;
        padding: 40px;
        align-items: start;
        text-align: start;
    }
    .footerWrapper {
        display: flex;
        gap: 100px;
        margin-left: 100px;
    }
    .footerWrapper h1 {
        font-size: 1em;
        font-weight: 700;
    }
    .footerWrapper p {
        font-size: .8em;
        width: 15vw;
        margin-top: 15px;
    }
    .iconsWrapper {
        display: flex;
        gap: 12px;
        margin-top: 15px;
        cursor: pointer;
    }
    .icon img {
        height: 24px;
    }
    a {
        text-decoration: none;
        border: none;
    }
</style>