<template>
  <div id="calendar-event">
        <div class="alert text-center" :class="alertColor">
            <template v-if="!event.edit">

            
                <div>
                
                <slot name="eventProirity" :priorityDisplayName="priorityDisplayName">
                    <strong>{{ priorityDisplayName }}</strong>
                </slot>
                </div>

                
                <slot :event="event">
                    <div>{{ event.title }}</div>
                </slot>

                <div>
                <i class="fas fa-edit me-2" role="button" @click="editEvent()"></i>
                <i class="far fa-trash-alt" role="button"  @click="deleteEvent()"></i>
                </div>
            </template>
            <template v-else>
                <input type="text" class="form-control" 
                :placeholder="event.title" 
                v-model="newEventTitle"
                ref="newEventTitleInput"
                @input="setNewEventTitle($event)"/>
                <select class="form-select mt-2" v-model="newEventPriority">
                    <option value="-1">Hoch</option>
                    <option value="0">Mittel</option>
                    <option value="1">Tief</option>
                </select>
                <hr />
                <i class="fas fa-check" role="button" @click="updateEvent()"></i>
            

            </template>
        </div>
    </div>
</template>

<script>
import Store from '@/store';
export default {
    name:"CalenderEvent",
    props:{
        event: Object,
        day:Object,
    },
    data(){
        return {
            newEventTitle:"",
            newEventPriority: this.event.priority,
        }
    },
    computed:{
        priorityDisplayName(){
            switch (this.event.priority) {
                case 1:
                    return "tief";
                    
                case 0:
                    return "Mittel";
                case -1:
                    return "Hoch";
            
                default:
                    return "Unbekante Prio";
            }
        },
        alertColor(){
            return "alert-" + this.event.color;
        }
        
    },methods:{
        editEvent(){
            Store.mutations.editEvent(this.day.id, this.event.title);
            this.$nextTick(()=>{
                this.$refs.newEventTitleInput.focus();

            })
        },
        updateEvent(){
            Store.mutations.updateEvent(this.day.id, this.event.title,{title:this.newEventTitle, priority: this.newEventPriority} );

        },
        deleteEvent(){
            Store.mutations.deleteEvent(this.day.id, this.event.title );

        },
        setNewEventTitle(event){
            this.newEventTitle= event.target.value;
        }
        
    }
}
</script>

<style scoped>

</style>