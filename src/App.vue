<script setup>
import { ref, computed, onMounted } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
import Afilasi from './components/Afilasi.vue';
import SSense from './components/SSense.vue';
// import { RouterLink, RouterView } from 'vue-router'

function getImageUrl(name) {
  return new URL(`../assets/${name}.jpg`, 
  import.meta.url).href
  } 

const imgStyling = ({width:'100vw'})

const clipPathStyle = ref({})

const imgUrlsObject = { afilasi: [ "afilasi-DIAPHORA","" ] , 
ssense: ["SSENSE-margiela", "" ] }

//follow mouse clipmask function


// defineProps({
//   stackUrl: {
//     type: String,
//     required: true
//   }
// })
console.log(imgUrlsObject.ssense[0])
</script>

<template>

  <header>


    <div class="wrapper">
      <img alt="Vue logo" class="logo" 
      src="@/assets/JasLogoSmall0.svg" 
      width="15" height="15" />
      <HelloWorld msg="offline" />
      <Afilasi />
      <SSense />
    <!-- <CoverImg /> -->
      <!-- <div class="imgContainer" @mousemove="updateClipPathStyle">
        <img :style="[imgStyling]" src="./assets/ARCA.jpeg" 
        />
        <img :style="[clipPathStyle, imgStyling, imgFilter]" 
        src="./assets/Screen-Shot-2021-10-04-at-18.00.40.png" 
        />
      </div> -->
      <!-- <img src="./assets/arca-Cover.jpeg"/> -->
    </div>
  </header>

  <!-- <RouterView /> -->
</template>





<style scoped>
/* .imgContainer {
  position: relative;
} */

/* img {
  position: absolute;
  top: 50px;
  left: 50px;
} */

.wrapper{
  position: relative;
}

.wrapper {
  position:relative;
}


</style>
