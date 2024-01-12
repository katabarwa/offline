<script setup>
import {ref} from 'vue';

const clipPathStyle = ref({})
let imgClicks = 0

const updateClipPathStyle = (e) => {
  const x = e.clientX;
  const y = e.clientY;
  console.log(clipPathStyle.value, "clippathvalue")
  clipPathStyle.value = {
    clipPath: `circle(100px at ${x}px ${y}px`
  };

};

function counter() {
console.log("+1")
  imgClicks++
console.log(imgClicks)
  if (imgClicks === 5) {
      imgClicks = 0
  }
}

function getImageUrl(name) {
  return new URL(`../assets/${name}.jpg`, import.meta.url).href
  } 


 
 


const imgStylingObject = {width: "100vw", height: "70vh", position: "absolute",
                          top: "83vh", left: "35px", mixBlendMode: 'difference', 
                          overflow: "hidden", objectFit: "cover"}
const imgFilter = ({mixBlendMode: 'difference'})
const coverImgs = ref({afilasi:["afilasi-Cover","afilasi-DIAPHORA"],
                  ssense:["SSENSE-arca-Cover","SSENSE-margiela"]}) 
const ssenseH3 = {position: "absolute", top: "142vh", left: "35px"}
 
  

</script>
<template>
    <div class="coverImg" 
    
    @mousemove="updateClipPathStyle">
      <img :style=imgStylingObject :src=getImageUrl(coverImgs.ssense[1]) @click="counter()" />
      <img :style="[imgStylingObject, clipPathStyle]" :src=getImageUrl(coverImgs.ssense[0]) @click="counter()" />

    </div>
    <h3 :style="ssenseH3">
        SSENSE signage developed during the rebranding of the company under the tutorship of Director Eric Hu and Art Director Matthew Tsang
        <a href="https://j-uk.art" target="_blank" rel="noopener">j-uk.art</a>
      </h3>
</template>



