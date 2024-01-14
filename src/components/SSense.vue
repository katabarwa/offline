<script setup>
import {ref} from 'vue';
  

const clipPathStyle = ref({})
let imgClicks = 0

const updateClipPathStyle = (e) => {
  const x = e.clientX;
  const y = e.clientY;
  console.log(clipPathStyle.value, "clippathvalue")
  clipPathStyle.value = {
    clipPath: `circle(100px at ${x}px ${y-300}px`
  };

};

function removeClipPath() {
  clipPathStyle.value = ""
}

function counter() {
console.log("+1")
  imgClicks++
console.log(imgClicks)
  if (imgClicks === 3) {
      imgClicks = 0
  }
}

function getImageUrl(name) {
  return new URL(`../assets/${name}.jpg`, import.meta.url).href
  } 


 
 


const imgStylingObject = {width: "66.5vw", height: "60vh", position: "absolute",
                          top: "90vh", left: "35px", mixBlendMode: 'difference', 
                          overflow: "hidden", objectFit: "cover"}
const imgFilter = ({mixBlendMode: 'difference'})
const coverImgs = ref({afilasi:["afilasi-Cover","afilasi-DIAPHORA"],
                  ssense:["SSENSE-arca-Cover","SSENSE-margiela","SSENSE-arcadia"]}) 
const ssenseH3 = {position: "fixed", bottom: "5px", left: "66.5vw", lineHeight: 1.14, fontSize: "12px",
paddingLeft:"35px", marginLeft:"5px"}
 
  

</script>
<template>
    <div class="coverImg" 
    @mousemove="updateClipPathStyle"
    @mouseleave="removeClipPath"
    >
    
      <img :style=imgStylingObject :src=getImageUrl(coverImgs.ssense[imgClicks+1]) />
      <img @click=counter() :style="[imgStylingObject, clipPathStyle]" :src=getImageUrl(coverImgs.ssense[imgClicks])  />

    </div>
    <h3 :style="ssenseH3">
        SSENSE signage developed during the rebranding of the company under the tutorship of Director Eric Hu and Art Director Matthew Tsang. More to see at
        <a href="https://j-uk.art" target="_blank" rel="noopener">j-uk.art</a>
      </h3>
</template>



