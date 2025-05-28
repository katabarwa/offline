<script setup>
import {ref } from 'vue';

const clipPathStyle = ref({})
const imgClicks = ref(0);

const updateClipPathStyle = (e) => {
  // Get mouse position relative to viewport

  const element = e.currentTarget;
  const rect = element.getBoundingClientRect();
  const x = e.clientX - rect.left; // X relative to element
  const y = e.clientY - rect.top;  // Y relative to element

  // Set Y offset as percentage of window height
  const offsetPercentage = 35; // 25% of window height
  const offsetY = (offsetPercentage / 100) * window.innerHeight;

  clipPathStyle.value = {
    clipPath: `circle(100px at ${x}px ${y - offsetY}px)`
  };
};

function removeClipPath() {
  clipPathStyle.value = ""
}

function counter() {
console.log(imgClicks.value)
  imgClicks.value++
console.log(imgClicks.value)
  if (imgClicks.value === 6) {
      imgClicks.value = 0
  }
}

function getImageUrl(name) {
  return new URL(`../assets/${name}.jpg`, import.meta.url).href
  } 
  
const imgStylingObject = {width: "66.5vw", height: "60vh", position: "absolute",
                          top: "42vh", left: "35px",
                          overflow: "hidden", objectFit: "cover"}
const imgStylingObject2 = {width: "66.5vw", height: "60vh", position: "absolute",
                          top: "42vh", left: "35px", mixBlendMode:"difference",
                          overflow: "hidden", objectFit: "cover"}
const coverImgs = ref({afilasi:["afilasi-DIAPHORA","afilasi-Cover","afialsi-elombe005", 
"afilasi-Genesis", "afilasi-odder", "afilasi-Spread170","afilasi-DIAPHORA"]}) 
const afilasiH3 = {position: "absolute", top: "42vh", left: "67vw", lineHeight: 1.14, fontSize: "8px", width: "25vw",
paddingLeft:"35px", marginLeft:"5px"}

console.log(coverImgs.value.afilasi[5])
</script>

<template>

<div class="coverImg" 
    @mousemove="updateClipPathStyle"
    @mouseleave="removeClipPath"
     >
      <img :style=imgStylingObject :src=getImageUrl(coverImgs.afilasi[imgClicks+1]) />
      <img @click=counter() :style="[imgStylingObject2, clipPathStyle]" :src=getImageUrl(coverImgs.afilasi[imgClicks])  />

</div>
    <h3 id="h3" :style= afilasiH3 >
      Concept & Design for Black Experience Isn't A Spectacle is an Afrocentric Referential Catalogue. More to see at <br>
        <a href="https://j-uk.art" target="_blank" rel="noopener">j-uk.art</a>
   </h3>
  </template>

