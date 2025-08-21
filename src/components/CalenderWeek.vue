<template>
    <div id="calender-week">
          <div class="card-group">
            <!-- Anfang: Template für die Calendar-Day-Component -->
            <CalenderDay v-for="day in calendarWeekData" :key="day.id"  :day="day"/>
            <!-- Ende: Template für die Calendar-Day-Component -->
          </div>
        </div>
  
</template>

<script>

import CalenderDay from './CalenderDay';
import store from '@/store';
export default {
    name:"CalenderWeek",
    components:{
        CalenderDay
    },
    data: function() {
        return{
            calendarWeekData: store.state.calendarWeekData,
        }
    }

}
</script>

<style scoped>

</style>