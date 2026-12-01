<script setup lang="ts">
import {ref,computed} from 'vue';
import {ArrowUpRight,Check} from 'lucide-vue-next';
import {img} from '../data';import {useUI} from '../store';
const props=defineProps<{embedded?:boolean}>();const ui=useUI();const active=ref(0);
const functions=[
  {
    "title": "Освещение",
    "description": "Свет, который меняется вместе с вашим днём. От мягкой подсветки утром до яркого рабочего освещения — без десятков выключателей.",
    "image": "/images/room-open-on.webp",
    "scenario": "Вечер дома",
    "story": "Одно касание: основной свет приглушается, подсветка кухни и ниш создаёт уютную атмосферу.",
    "points": [
      {
        "title": "Свет в каждой зоне",
        "description": "Регулируйте яркость и, при поддержке светильников, цветовую температуру."
      },
      {
        "title": "Без лишних движений",
        "description": "Датчики присутствия включают свет в проходах и выключают его, когда он не нужен."
      },
      {
        "title": "Одна команда вместо обхода комнат",
        "description": "Управляйте отдельными группами или всем освещением сразу."
      }
    ]
  },
  {
    "title": "Климат",
    "description": "В спальне прохладно, в ванной тепло, а в гостиной комфортно — температура учитывает назначение каждой комнаты.",
    "image": "/images/living.jpg",
    "scenario": "Возвращение домой",
    "story": "Перед вашим приездом отопление или кондиционер доводят помещения до заданной температуры.",
    "points": [
      {
        "title": "Индивидуальные зоны",
        "description": "Разные настройки для спальни, детской, гостиной и других помещений."
      },
      {
        "title": "Единое управление",
        "description": "Отопление, кондиционеры и тёплые полы согласованно работают по проекту."
      },
      {
        "title": "Меньше лишнего расхода",
        "description": "Расписание и датчики помогают не обогревать или охлаждать пустые комнаты."
      }
    ]
  },
  {
    "title": "Шторы и жалюзи",
    "description": "Естественный свет, приватность и защита от солнца без ручного управления каждой шторой.",
    "image": "/images/room-closed-on.webp",
    "scenario": "Спокойное утро",
    "story": "В назначенное время шторы плавно открываются, впуская дневной свет.",
    "points": [
      {
        "title": "Открытие на нужную высоту",
        "description": "Управляйте электрокарнизами и жалюзи по отдельности или группами."
      },
      {
        "title": "Реакция на солнце",
        "description": "При наличии датчиков шторы закрываются, когда помещение перегревается."
      },
      {
        "title": "Приватность вечером",
        "description": "Автоматическое закрытие по расписанию или вместе со сценарием освещения."
      }
    ]
  },
  {
    "title": "Безопасность",
    "description": "Знайте, что происходит дома, даже когда вас нет рядом. Система помогает замечать важные события и контролировать доступ.",
    "image": "/images/house.jpg",
    "scenario": "Вы в поездке",
    "story": "Датчик сообщает об открытии двери в режиме охраны, а в приложении можно проверить камеру при наличии связи.",
    "points": [
      {
        "title": "Контроль доступа",
        "description": "Умные замки и датчики дверей помогают отслеживать входы и выходы."
      },
      {
        "title": "Видеонаблюдение",
        "description": "Просматривайте доступные камеры с телефона или панели управления."
      },
      {
        "title": "Важные события",
        "description": "Настраивайте уведомления об открытии окон, движении и тревогах."
      }
    ]
  },
  {
    "title": "Мультимедиа",
    "description": "Музыка, кино и любимые передачи становятся частью интерьера, а не набором отдельных пультов.",
    "image": "/images/speaker.jpg",
    "scenario": "Домашний кинотеатр",
    "story": "Выбираете сценарий «Кино»: шторы закрываются, свет приглушается, совместимое оборудование запускается.",
    "points": [
      {
        "title": "Звук в разных комнатах",
        "description": "Включайте музыку во всём доме или выбирайте отдельную зону."
      },
      {
        "title": "Управление без лишних пультов",
        "description": "Совместимые телевизоры и аудиосистемы доступны через общий интерфейс."
      },
      {
        "title": "Атмосфера под событие",
        "description": "Объединяйте звук, свет и шторы для ужина, фильма или вечеринки."
      }
    ]
  },
  {
    "title": "Сценарии",
    "description": "Дом запоминает не только отдельные команды, но и привычные последовательности действий.",
    "image": "/images/phone.jpg",
    "scenario": "Выход из дома",
    "story": "Одно нажатие выключает ненужный свет, закрывает шторы и переводит выбранные системы в режим отсутствия.",
    "points": [
      {
        "title": "Сценарии под ваш ритм",
        "description": "Утро, работа, вечер, сон или собственные комбинации."
      },
      {
        "title": "Автоматический запуск",
        "description": "По времени, датчикам или другим настроенным условиям."
      },
      {
        "title": "Ручное управление остаётся",
        "description": "Запускайте и отменяйте действия с панели, телефона или выключателя."
      }
    ]
  },
  {
    "title": "Вентиляция",
    "description": "Свежий воздух без постоянного переключения режимов. Система учитывает качество воздуха и потребности помещений.",
    "image": "/images/flat.jpg",
    "scenario": "Ночь в спальне",
    "story": "При повышении CO₂ датчик передаёт сигнал, и совместимая вентиляция увеличивает воздухообмен.",
    "points": [
      {
        "title": "Контроль качества воздуха",
        "description": "Датчики CO₂ и влажности показывают, когда требуется усилить вентиляцию."
      },
      {
        "title": "Режимы по потребности",
        "description": "Скорость меняется по расписанию или показаниям датчиков."
      },
      {
        "title": "Согласованность с климатом",
        "description": "Настройки вентиляции учитывают отопление и охлаждение по проекту."
      }
    ]
  },
  {
    "title": "Защита от протечек",
    "description": "Помогает снизить риск ущерба от воды, даже если в момент аварии никого нет дома.",
    "image": "/images/tech.jpg",
    "scenario": "Протечка под мойкой",
    "story": "Датчик замечает воду, совместимый привод перекрывает кран, а владелец получает уведомление при наличии связи.",
    "points": [
      {
        "title": "Контроль уязвимых мест",
        "description": "Датчики размещают под мойками, рядом со стиральной машиной и сантехникой."
      },
      {
        "title": "Автоматическое перекрытие",
        "description": "Электроприводы закрывают подачу воды при срабатывании настроенного сценария."
      },
      {
        "title": "Информация о состоянии",
        "description": "Проверяйте события и доступные статусы в интерфейсе управления."
      }
    ]
  },
  {
    "title": "Сеть и связь",
    "description": "Надёжная сеть — основа умного дома. Она соединяет панели, контроллеры, камеры и датчики, чтобы команды доходили до устройств.",
    "image": "/images/tech.jpg",
    "scenario": "Интернет временно недоступен",
    "story": "При локальной архитектуре свет, шторы и другие настроенные сценарии продолжают работать внутри дома; удалённый доступ зависит от связи.",
    "points": [
      {
        "title": "Связь по всему объекту",
        "description": "Точки доступа и проводные подключения проектируются под планировку."
      },
      {
        "title": "Стабильная работа систем",
        "description": "Отдельные сегменты сети и подходящие контроллеры помогают снизить риск сбоев."
      },
      {
        "title": "Управление из любой комнаты",
        "description": "Панели и приложения подключаются к общей инфраструктуре; локальные функции не обязательно зависят от облака."
      }
    ]
  }
];
const current=computed(()=>functions[active.value]);
</script>
<template>
  <section class="function-details" :class="{embedded}">
    <div :class="{wrap:!embedded}">
      <h2 v-if="!embedded">Функции умного дома</h2>
      <p class="intro">От света и климата до безопасности — выберите, чем хотите управлять в своём доме.</p>
      <div class="function-tabs" aria-label="Системы умного дома">
        <button v-for="(f,i) in functions" :key="f.title" :class="{active:active===i}" :aria-pressed="active===i" @click="active=i">{{f.title}}</button>
      </div>
      <article class="function-card" :key="current.title">
        <div class="feature-photo"><img :src="img(current.image)" :alt="current.title"><div class="photo-caption"><span>{{current.scenario}}</span><p>{{current.story}}</p></div></div>
        <div class="function-copy">
          <h3>{{current.title}}</h3><p class="description">{{current.description}}</p>
          <div class="function-points"><div v-for="point in current.points" :key="point.title" class="function-point"><Check :size="19" :stroke-width="1.6" aria-hidden="true"/><div><h4>{{point.title}}</h4><p>{{point.description}}</p></div></div></div>
          <button class="feature-cta" @click="ui.modal=true">Обсудить решение <ArrowUpRight :size="18"/></button>
        </div>
      </article>
      <RouterLink v-if="!embedded" to="/features" class="feature-link">Все возможности и интерактивная демонстрация <ArrowUpRight :size="16"/></RouterLink>
    </div>
  </section>
</template>
<style scoped>
.function-details{background:#f5f4f1;color:#171717}.function-details.embedded{padding:0;background:transparent}.intro{max-width:660px;color:#555}.function-tabs{display:flex;flex-wrap:wrap;gap:8px;margin:28px 0}.function-tabs button{border:1px solid #d5d2cd;background:white;color:#222;padding:12px 18px;border-radius:30px;transition:background .2s,color .2s}.function-tabs button.active{background:#171717;color:white}.function-card{display:grid;grid-template-columns:1fr 1fr;background:#fff;border-radius:16px;overflow:hidden;margin:24px 0;border:1px solid #e3e1dc}.feature-photo{position:relative;min-height:480px;overflow:hidden;background:#272727;display:flex;align-items:flex-end}.feature-photo>img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}.feature-photo:after{content:'';position:absolute;inset:0;background:linear-gradient(180deg,transparent 35%,rgba(0,0,0,.78) 100%);pointer-events:none}.photo-caption{position:relative;z-index:1;color:white;padding:clamp(22px,3vw,40px);width:100%}.photo-caption span{display:block;font-family:'Cormorant Garamond',Georgia,serif;font-size:clamp(27px,3vw,43px);line-height:1.05;margin-bottom:12px}.photo-caption p{font-size:14px;line-height:1.65;margin:0;max-width:520px;color:#f5f5f5}.function-copy{padding:clamp(24px,3.8vw,52px);align-self:center}.function-copy h3{font-size:clamp(27px,3vw,42px);line-height:1.1;margin:0 0 16px;font-weight:600;letter-spacing:-.04em}.description{font-size:15px;color:#555;max-width:none;margin-bottom:22px}.function-points{margin:0 0 25px;border-top:1px solid #e7e4df}.function-point{display:grid;grid-template-columns:24px 1fr;gap:12px;padding:17px 0;border-bottom:1px solid #e7e4df}.function-point svg{margin-top:3px;color:#827464}.function-point h4{font-size:15px;font-weight:700;margin:0 0 5px}.function-point p{font-size:13px;color:#555;line-height:1.55;margin:0;max-width:none}.feature-cta{background:#171717;color:white;justify-content:space-between;gap:36px;padding:15px 20px}.feature-link{display:inline-flex;align-items:center;gap:8px;text-decoration:underline;text-underline-offset:5px}@media(max-width:850px){.function-card{grid-template-columns:1fr}.feature-photo{min-height:340px}.function-copy{padding:26px}}@media(max-width:480px){.function-tabs button{padding:9px 13px;font-size:12px}.feature-photo{min-height:300px}}
</style>
