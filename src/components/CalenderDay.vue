<template>
    <div class="card border-start" :class="cardClasses" >
              <div class="card-header text-center" role="button" :class="cardHeaderClasses">
                <strong>{{ day.fullName }}</strong>
              </div>
              <div class="card-body">
                
                <CalenderEvent v-for="event in day.events" :key="event.title" :event="event" :day="day" >
                  <template v-slot:eventProirity="slotProps"><h5> {{ slotProps.priorityDisplayName }}</h5></template>
                  <template v-slot="slotProps">
                    <i>
                      {{ slotProps.event.title }}

                    </i>
                </template>
                </CalenderEvent>
                
              </div>
            </div>

</template>

<script>
import store from '@/store';
import CalenderEvent from './CalenderEvent';
//import store from '@/store';
export default {
    name: "CalenderDay",
    components: {
        CalenderEvent,
    },
    props: {
        //day: Object,
        day:{
          type: Object,
          required: true,
          default: function(){
            return{
              id:-1,
              fullName: "Fehler Wochentage",
              events:[],
            };
          },
          validator: function(value){
            if(Object.keys(value).includes("id")){
              return true;
            }
          },
        },
    },
    computed:{
      cardClasses(){
        return this.day.id === store.getters.activeDay().id ? ["border-primary"] : null;

      },
      cardHeaderClasses(){
         return this.day.id === store.getters.activeDay().id ? ["bg-primary", "text-white"] : null;
      }
    }
}
</script>

<style scoped>

</style>