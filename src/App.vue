<script setup>
import { ref, computed, onMounted } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
import Afilasi from './components/Afilasi.vue';
import SSense from './components/SSense.vue';
// import { useScreenOrientation } from '@vueuse/core'

// const {
// isSupported, 
// orientation,
// angle,
// lockOrientation, 
// unlockOrientation,
// } = useScreenOrientation()  

// import { RouterLink, RouterView } from 'vue-router'



var x = ref()
var x1 = ref()

function display_c() {
  setTimeout(display_ct, 1000);
}
// const sunIconStyling = ref({display:"block"})

function display_ct() {
  x.value = new Date();

  var month=x.value.getMonth()+1;
  var day=x.value.getDate();
  var year=x.value.getFullYear();
  var hour=x.value.getHours();
  var minute=x.value.getMinutes();
  var second=x.value.getSeconds();
  // if (hour > 5 && hour < 16 ){
  //   let daylight = sunIconStyling.value.display;
  // console.log(daylight)
  //   daylight = "block"
  //   console.log(daylight)
  // }
  if(hour <10 ){hour='0'+hour;}
  if(minute <10 ) {minute='0' + minute; }
  if(second<10){second='0' + second;}
  if (month <10 ){month='0' + month;}
  if (day <10 ){day='0' + day;}
  if (month==="01"){month="JAN"}

    x1.value = hour + ":" + minute + ":" + second + " " + month + " " + day +  " " + year;
    display_c();
}

display_ct()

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
      <img alt="Offline Logo" class="logo" 
      src="@/assets/jassy.jpg" 
      width="22" height="25"
       />
      <h3 class="about">Jesse Katabarwa is a creative technologist, an art director, type designer working in the field of visual inter-arts. His work has been exhibited as part of the 100 beste plakate exhibition that took place in Austria, Switzerland and at the Kulturforum in Berlin. He’s been awarded for best student work at the Weltformat 14 Plakatfestival in Luzern, Switzerland. His work has been published by multiple magazines such has Pica, Tunica, IDpure, HORT 20 years Comic and Mold Magazine. Some of his work has been screened at Centre Phi, Centre de Design and at la Cinémathèque Québécoise. During his time at SSENSE he was part of an highly creative and radical thinking team and realized projects at the frontier of technology, culture and fashion working with international clients such as David Chipperfield Architects. Worked on an array of activations from visual communication to wayfinding, rebranding, editorial and art direction. Selected clients include Arca, Reebok, Drake Scorpio Tour, Virgil Abloh, SSENSE and 032c.</h3>
      <h3 class="aboutPortrait">Jesse Katabarwa is a creative technologist, an art director, type designer working in the field of visual inter-arts. His work has been exhibited as part of the 100 beste plakate exhibition that took place in Austria, Switzerland and at the Kulturforum in Berlin. He’s been awarded for best student work at the Weltformat 14 Plakatfestival in Luzern, Switzerland. His work has been published by multiple magazines such has Pica, Tunica, IDpure, HORT 20 years Comic and Mold Magazine.</h3>
    <!-- <HelloWorld msg="jas.offline" /> -->
    <div class="time">
      <!-- automate sunIcon so it rize at the edge of image below -->
     <img class="sunIcon" alt="sunIcon" src="./assets/sunIcon.svg" width="18" height="101"
     /> {{ x1 }}
    </div>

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
.logo {
  position:fixed;
  top: 5px;
  left:5px;
}
.about {
  position: absolute;
  top:5px;
  left:35px;
  font-family: Helvetica, Arial, sans-serif ;
  line-height: 1.34;
  letter-spacing:1px;
  width:89vw;
}

.aboutPortrait {
  display: none;
}

.time {
  display: flex;
  flex-direction: row;
  position: absolute;
  top:160px;
  left:87vw;
}

@media (orientation: portrait) {
    .about {
      display: none;
    }
    .time {
      position: absolute;
      top:-50px;
      right:10px;
      left:auto;
    }
    .sunIcon {
      position: absolute;
      top: -38px;
      right: 155px;
    }

    .aboutPortrait {
      width:80vw;
      display: block;
      position: absolute;
      top:0;
      left: 35px;
      font-family: Helvetica, Arial, sans-serif ;
      line-height: 1.34;
      letter-spacing:1px;
    }
  }





.wrapper{
  position: relative;
  /* padding: 25px 5px 5px 50px */
  margin-top  : 50px;
  margin-bottom: 50px;
}


</style>
