<script setup lang="ts">
import {computed,ref} from 'vue';import {img} from '../data';import {Sun,ShieldCheck,Leaf,Smartphone,Clock,Heart,UserRound,ArrowUpRight} from 'lucide-vue-next';
const props=defineProps<{mode:string,embedded?:boolean}>();
const benefits=[['Комфорт','Свет, температура и шторы подстраиваются под привычки.',Heart],['Безопасность','Датчики и уведомления помогают вовремя заметить проблему.',ShieldCheck],['Экономия ресурсов','Управление по расписанию и присутствию снижает лишнее потребление.',Leaf],['Удалённый контроль','Проверяйте состояние дома со смартфона.',Smartphone],['Экономия времени','Одна команда запускает целый сценарий.',Clock],['Персонализация','Настройки для разных комнат и членов семьи.',Sun]];
const devices=[
  {
    "title": "Сенсорные выключатели",
    "category": "Свет",
    "description": "Управление светом и запуск привычных сценариев с настенной клавиши.",
    "photo": "https://www.notebookcheck.net/fileadmin/Notebooks/News/_nc5/Aqara-releases-new-Shutter-Switch-with-Thread-and-Zigbee.png",
    "fallback": "/images/devices/device-1.svg"
  },
  {
    "title": "Панели управления",
    "category": "Управление",
    "description": "Единый интерфейс для света, температуры, штор и других систем.",
    "photo": "https://cdn03.plentymarkets.com/a3572c0uie7d/item/images/30603/full/wall-display-touch-schwarz-frontal.jpg",
    "fallback": "/images/devices/device-2.svg"
  },
  {
    "title": "Термостаты",
    "category": "Климат",
    "description": "Поддерживают заданную температуру в отдельных помещениях.",
    "photo": "https://images.ctfassets.net/a3qyhfznts9y/1QhWWSh20PsymThL95aBPf/8013bc65331bc5588b9cb3c2eed5bd24/HeatPump01_5.jpeg?fl=progressive&fm=jpg&h=938&q=80&w=1500",
    "fallback": "/images/devices/device-3.svg"
  },
  {
    "title": "Приводы штор",
    "category": "Комфорт",
    "description": "Открывают и закрывают шторы по расписанию или команде.",
    "photo": "https://static.tildacdn.net/tild6264-3263-4264-a563-303836633234/AqaraCurtainDriverE1.jpg",
    "fallback": "/images/devices/device-4.svg"
  },
  {
    "title": "Видеокамеры",
    "category": "Безопасность",
    "description": "Помогают контролировать входные зоны и события на объекте.",
    "photo": "https://www.aqarastore.com.au/cdn/shop/products/3_75cfa95c-49b5-4459-80f8-cc1a42022e32_1200x1200.png?v=1700446736",
    "fallback": "/images/devices/device-5.svg"
  },
  {
    "title": "Датчики протечки",
    "category": "Безопасность",
    "description": "Обнаруживают воду и передают сигнал для аварийного сценария.",
    "photo": "https://www.beattys.ie/cdn/shop/products/10122803-201713.jpg?v=1691168391&width=640",
    "fallback": "/images/devices/device-6.svg"
  },
  {
    "title": "Умные замки",
    "category": "Безопасность",
    "description": "Управление доступом без обычного ключа при поддержке выбранной модели.",
    "photo": "https://everking.ae/cdn/shop/files/61n52eEM4-L.jpg?v=1767961264&width=1946",
    "fallback": "/images/devices/device-7.svg"
  },
  {
    "title": "Контроллеры",
    "category": "Управление",
    "description": "Объединяют совместимые устройства и выполняют сценарии.",
    "photo": "https://cdn.mwave.com.au/images/400/aqara_m3_smart_home_hub_ac79899_30676.jpg",
    "fallback": "/images/devices/device-8.svg"
  },
  {
    "title": "Датчики движения",
    "category": "Свет",
    "description": "Запускают освещение и другие действия по обнаружению движения.",
    "photo": "https://www.istorm.gr/cdn/shop/files/007_product_poster.png?v=1722581483&width=1445",
    "fallback": "/images/devices/device-9.svg"
  }
];
const team=[
  {
    "role": "Руководитель проекта",
    "description": "Согласовывает задачи, бюджет и сроки. Координирует работу специалистов от первого обсуждения до сдачи объекта.",
    "photo": "https://images.unsplash.com/photo-1560250097-0b93528c311a?auto=format&fit=crop&w=700&q=85"
  },
  {
    "role": "Инженер-проектировщик",
    "description": "Разрабатывает схемы, определяет состав системы и подбирает совместимое оборудование.",
    "photo": "https://images.unsplash.com/photo-1580489944761-15a19d654956?auto=format&fit=crop&w=700&q=85"
  },
  {
    "role": "Инженер по интеграции",
    "description": "Программирует сценарии, настраивает интерфейсы и проверяет взаимодействие систем.",
    "photo": "https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=700&q=85"
  },
  {
    "role": "Специалист по монтажу",
    "description": "Устанавливает оборудование, выполняет пусконаладку и проверяет работу на объекте.",
    "photo": "https://images.unsplash.com/photo-1506794778202-cbf60668ebc1?auto=format&fit=crop&w=700&q=85"
  }
];
const filter=ref('Все');const filtered=computed(()=>devices.filter(d=>filter.value==='Все'||d.category===filter.value));
const unavailable=ref<string[]>([]);const failed=(key:string)=>{if(!unavailable.value.includes(key))unavailable.value.push(key)};
function fallback(e:Event,path:string){const el=e.target as HTMLImageElement;if(el.dataset.fallback)return;el.dataset.fallback='true';el.src=img(path)}
</script>
<template>
<section class="universal-section" :class="['universal-'+mode,{embedded}]">
<div :class="{'wrap':!embedded}">
<h2 v-if="!embedded">{{mode==='benefits'?'Зачем нужен умный дом':mode==='equipment'?'Оборудование для умного дома':'Команда проекта'}}</h2>
<p class="section-intro">{{mode==='benefits'?'Технологии для повседневной жизни, а не ради технологий.':mode==='equipment'?'От настенных выключателей до центрального контроллера. Состав системы подбирается под архитектуру, интерьер и задачи объекта.':'От проектирования до запуска — каждый специалист отвечает за свою часть работы.'}}</p>
<template v-if="mode==='equipment'">
<div class="tabs"><button v-for="f in ['Все','Свет','Управление','Климат','Комфорт','Безопасность']" :key="f" :class="{selected:filter===f}" :aria-pressed="filter===f" @click="filter=f">{{f}}</button></div>
<div class="equipment-grid"><article v-for="d in filtered" :key="d.title"><div class="device-visual"><img :src="d.photo" :alt="d.title" loading="lazy" referrerpolicy="no-referrer" @error="fallback($event,d.fallback)"/></div><div class="device-copy"><small>{{d.category}}</small><h3>{{d.title}}</h3><p>{{d.description}}</p></div></article></div>
<p class="note">На фотографиях — примеры моделей. Конкретные производители и совместимость определяются при проектировании.</p>
</template>
<template v-else-if="mode==='team'">
<div class="team-grid"><article v-for="t in team" :key="t.role"><div class="team-visual"><img v-if="!unavailable.includes(t.role)" :src="t.photo" :alt="'Иллюстративный портрет — '+t.role" loading="lazy" referrerpolicy="no-referrer" @error="failed(t.role)"/><UserRound v-else :size="72" :stroke-width="1"/></div><h3>{{t.role}}</h3><p>{{t.description}}</p></article></div><p class="note">Демонстрационные портреты и роли. При адаптации сайта заменяются данными реальных сотрудников.</p>
</template>
<div v-else class="benefits-grid"><article v-for="b in benefits" :key="String(b[0])"><component :is="b[2]" :size="38" :stroke-width="1.2"/><h3>{{b[0]}}</h3><p>{{b[1]}}</p></article></div>
<RouterLink v-if="!embedded" :to="'/'+mode" class="more">Подробнее <ArrowUpRight :size="16"/></RouterLink>
</div></section>
</template>
<style scoped>
.universal-section{background:#f5f4f1;color:#171717}.universal-section.embedded{padding:0;background:transparent}.section-intro{max-width:680px;color:#555}.equipment-grid,.benefits-grid,.team-grid{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:22px;margin:32px 0}.equipment-grid article{min-width:0;background:white;border:1px solid #e3e1dc;border-radius:12px;overflow:hidden}.device-visual{background:#fff;overflow:hidden;aspect-ratio:4/3;display:grid;place-items:center}.device-visual img{width:100%;height:100%;object-fit:contain;display:block;transition:transform .35s}.equipment-grid article:hover img{transform:scale(1.045)}.device-copy{padding:22px;border-top:1px solid #eeece8}.device-copy small{color:#777}.universal-section h3{font-size:19px;line-height:1.35;margin:8px 0}.universal-section article p{margin:0;color:#555;font-size:14px}.team-grid{grid-template-columns:repeat(4,minmax(0,1fr));gap:22px}.team-visual{aspect-ratio:3/4;background:#e6e3df;overflow:hidden;display:grid;place-items:center;margin-bottom:18px;border-radius:8px}.team-visual img{display:block;width:100%;height:100%;object-fit:cover;object-position:center 35%;filter:saturate(.7)}.team-grid h3{margin:0 0 8px}.benefits-grid article{min-width:0;padding:clamp(20px,2.4vw,36px);background:white;border:1px solid #e3e1dc;border-radius:12px;display:flex;flex-direction:column;align-items:flex-start;gap:12px}.benefits-grid article h3{margin:0;overflow-wrap:anywhere;font-size:clamp(18px,1.5vw,22px)}.benefits-grid article p{line-height:1.65;overflow-wrap:anywhere}.benefits-grid article svg{flex-shrink:0;margin-bottom:4px}.note{font-size:12px;color:#696969;max-width:none}.more{display:inline-flex;align-items:center;gap:8px;text-decoration:underline;text-underline-offset:5px}.tabs{flex-wrap:wrap}@media(max-width:900px){.equipment-grid,.benefits-grid,.team-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}@media(max-width:520px){.equipment-grid,.benefits-grid,.team-grid{grid-template-columns:1fr}.team-visual{aspect-ratio:4/3}.device-copy{padding:18px}}
</style>
