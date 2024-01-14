<script setup>
import {ref, computed, onMounted } from 'vue';

const clipPathStyle = ref({})
let imgClicks = 0

const updateClipPathStyle = (e) => {
  const x = e.clientX;
  const y = e.clientY;
  console.log(clipPathStyle.value, "clippathvalue")
  clipPathStyle.value = {
    clipPath: `circle(100px at ${x}px ${y-180}px`
  };

};

function removeClipPath() {
  clipPathStyle.value = ""
}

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
  
const imgStylingObject = {width: "66.5vw", height: "60vh", position: "absolute",
                          top: "185px", left: "35px",mixBlendMode: 'difference',
                          overflow: "hidden", objectFit: "cover"}
const imgFilter = ({mixBlendMode: 'difference'})
const coverImgs = ref({afilasi:["afilasi-Cover","afilasi-DIAPHORA","afialsi-elombe005", 
"afilasi-Genesis", "afilasi-odder", "afilasi-Spread170"],
                  ssense:["SSENSE-arca-Cover","SSENSE-margiela"]}) 
const afilasiH3 = {position: "absolute", top: "64vh", left: "66.5vw", lineHeight: 1.14, fontSize: "12px", width: "25vw",
paddingLeft:"35px", marginLeft:"5px"}
</script>

<template>
<div class="coverImg" 
    @mousemove="updateClipPathStyle"
    @mouseleave="removeClipPath"
     >
      <img :style=imgStylingObject :src=getImageUrl(coverImgs.afilasi[imgClicks+1]) />
      <img @click=counter() :style="[imgStylingObject, clipPathStyle]" :src=getImageUrl(coverImgs.afilasi[imgClicks])  />

</div>
    <h3 :style= afilasiH3 >
        Black Experience Isn't A Spectacle is an Afrocentric Referential Catalog, Concept & Design by 
        <a href="https://j-uk.art" target="_blank" rel="noopener">j-uk.art</a>
   </h3>
  </template>

