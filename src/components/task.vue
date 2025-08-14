<script setup>
import {computed, ref} from 'vue'
const tasks=ref([
  {
    id: 1,
    title: "Household Chores",
    status: "COMPLETED"
  },
  {
    id: 2,
    title: "Complete Vue.js Assignment",
    status: "ACTIVE"
  },
  {
    id: 3,
    title: "Buy Groceries",
    status: "ACTIVE"
  },
  {
    id: 4,
    title: "Call Mom",
    status: "ACTIVE"
  }
])

const newTaskTitle= ref('');

const activeTask= computed(()=>tasks.value.filter(el=>el.status=="ACTIVE"))
const completedTasks= computed(()=>tasks.value.filter(el=>el.status=="COMPLETED"))

function deleteItem(id){
  const task = tasks.value.find((el) => el.id == id);
  if (task) task.status = "DELETED";
}

function changeTaskStatus(id){
    const task= tasks.value.find((el)=>el.id==id)
    if(task){
        task.status=task.status=='ACTIVE' ? 'COMPLETED' : 'ACTIVE'
    }
}

function addTask(){
    tasks.value.push({
        id:tasks.value.length+1,
        title: newTaskTitle.value,
        status: "ACTIVE"
    });
    newTaskTitle.value='';
}

</script>


<template>
    <header><h1>Doo it Raaa!</h1>
        <div>
            <input type="text" v-model="newTaskTitle"/>
            <button @click="addTask()">Create!</button>
        </div>
    </header>
    <main>
        <div v-if="activeTask.length>0">Add and Remind here!
        <ul >
            <li v-for="item in activeTask" :key="item.id">
                <span>
                    <input type="checkbox" @change="()=>changeTaskStatus(item.id)"/>
                    <span>{{ item.title }}</span>
                </span>
                <div>
                    <button @click="deleteItem(item.id)"><i class="fas fa-trash"></i></button>
                </div>
            </li>
        </ul>
         </div>
        <div v-if="completedTasks.length > 0">Reminded & Completed here!
            <ul>
            <li v-for="item in completedTasks" :key="item.id">
                <span>
                    <input type="checkbox" 
                     @change="changeTaskStatus(item.id)"
                    :checked="item.status === 'COMPLETED'"/>
                    <span><s>{{ item.title }} </s></span>
                </span>
                <div>
                    <button @click="deleteItem(item.id)"><i class="fas fa-trash"></i></button>
                </div>
            </li>
        </ul>
        </div>
    </main>
</template>