<template>
  <div class="filter">
    <div class="item" @click="filterStatus('')">
      All
    </div>

    <div class="item" @click="filterStatus('Alive')">
      Alive
    </div>

    <div class="item" @click="filterStatus('Dead')">
      Dead
    </div>

    <div class="item" @click="filterStatus('unknown')">
      Unknown
    </div>
  </div>
</template>

<script>
import { useStore } from 'vuex'

export default {
  setup() {
    const store = useStore()

    const filterStatus = (status) => {
      store.dispatch('filterByStatus', status)
    }

    return {
      filterStatus
    }
  }
}
</script>
<style lang="scss">
.filter {
  width: 400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  border-radius: 10px;
  overflow: hidden;

  .item {
    padding: 1rem 0.5rem;
    background-color: var(--background-card);
    text-align: center;
    cursor: pointer;

    &:hover {
      color: var(--text-orange);
    }
  }
}
</style>