<script setup lang="ts">
import { computed, ref } from 'vue'
const scenes = [
 {name:'Утро', light:75,temp:22,curtain:true,media:false,description:'Мягкий утренний свет и открытые шторы.'},
 {name:'День',light:100,temp:23,curtain:true,media:false,description:'Максимум естественного света и комфортный климат.'},
 {name:'Вечер',light:45,temp:24,curtain:false,media:false,description:'Тёплый свет и спокойная атмосфера для отдыха.'},
 {name:'Кино',light:12,temp:22,curtain:false,media:true,description:'Приглушённый свет, закрытые шторы и включённый экран.'},
 {name:'Уехал',light:0,temp:18,curtain:false,media:false,description:'Освещение и мультимедиа выключены, климат в экономичном режиме.'}
]
const active=ref(2), light=ref(45), temp=ref(24), curtain=ref(false), media=ref(false), message=ref('')
function choose(i:number){const s=scenes[i];active.value=i;light.value=s.light;temp.value=s.temp;curtain.value=s.curtain;media.value=s.media;message.value=''}
function launch(){choose(active.value);message.value='Сценарий применён в демонстрации'}
const photos = ['closed-off','open-off','closed-on','open-on'].map(name => ({name, src: `${import.meta.env.BASE_URL}images/room-${name}.webp`}))
const currentPhoto = computed(() => `${curtain.value?'open':'closed'}-${media.value?'on':'off'}`)
const visual = computed(() => ({filter: `brightness(${(curtain.value?0.65:0.14)+light.value*(curtain.value?0.005:0.014)}) sepia(${Math.max(0,temp.value-22)*0.045}) hue-rotate(${Math.min(0,temp.value-22)*4}deg)`}))
</script>
<template>
<section class="dark"><div class="wrap split demo"><div><h2>Дом меняется<br>вместе с вами</h2><div class="tabs"><button v-for="(s,i) in scenes" :key="s.name" :class="{selected:active===i}" :aria-pressed="active===i" @click="choose(i)">{{s.name}}</button></div><p>{{scenes[active].description}}</p><RouterLink to="/features">Смотреть сценарии →</RouterLink><p class="demo-note">Интерактивная демонстрация · без подключения оборудования</p></div>
<div class="recota-live"><div class="room" :class="{'curtains-open':curtain,'media-on':media}"><div class="room-visual" :style="visual"><img v-for="photo in photos" :key="photo.name" :src="photo.src" :class="{visible:currentPhoto===photo.name}" :aria-hidden="currentPhoto!==photo.name" alt="Гостиная с панорамными окнами" loading="eager" decoding="async"></div><div class="room-status"><span>{{curtain?'Шторы открыты':'Шторы закрыты'}}</span><span>{{temp}} °C</span><span>{{media?'Экран включён':'Экран выключен'}}</span></div></div>
<div class="control"><b>{{scenes[active].name.toUpperCase()}}</b><label>Освещение {{light}}%<input type="range" v-model.number="light" min="0" max="100" @input="message=''" ></label><label>Температура {{temp}} °C<input type="range" v-model.number="temp" min="16" max="30" @input="message=''" ></label><button class="outline" :aria-pressed="curtain" @click="curtain=!curtain;message=''">Шторы: {{curtain?'открыты':'закрыты'}}</button><button class="outline" :aria-pressed="media" @click="media=!media;message=''">Мультимедиа: {{media?'вкл.':'выкл.'}}</button><button @click="launch">Запустить сценарий</button><small role="status">{{message}}</small></div></div></div></section>
</template>
<style scoped>
.demo-note{font-size:12px;opacity:.65}.demo{display:grid;grid-template-columns:minmax(230px, .75fr) minmax(0,2fr);gap:28px;align-items:center}.recota-live{display:grid;grid-template-columns:minmax(0,1fr) 220px;align-items:center;gap:16px;min-width:0}.room{position:relative;overflow:hidden;aspect-ratio:16/9;background:#171717}.room-visual{position:absolute;inset:0;transition:filter .65s ease}.room-visual img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;opacity:0;transition:opacity .65s ease}.room-visual img.visible{opacity:1}.room-status{position:absolute;bottom:0;left:0;right:0;display:flex;flex-wrap:wrap;gap:5px 12px;padding:8px;background:#111b;color:white;font-size:10px}.recota-live .control{width:100%;box-sizing:border-box}.control input{width:100%;accent-color:#009fa8}.control small:empty{display:none}.tabs{flex-wrap:wrap}@media(max-width:1100px){.demo{grid-template-columns:1fr}.recota-live{grid-template-columns:minmax(0,1fr) 220px}}@media(max-width:650px){.recota-live{grid-template-columns:1fr}}@media(prefers-reduced-motion:reduce){.room-visual,.room-visual img{transition:none}}
</style>
