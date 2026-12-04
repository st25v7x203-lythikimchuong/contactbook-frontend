<script>
export default {
  props: {
    modelValue: {
      type: String,
      default: "",
    },
  },
  emits: ["update:modelValue"],
};
</script>

<template>
  <div class="input-group">
    <input
      type="text"
      class="form-control"
      placeholder="Nhập thông tin cần tìm..."
      :value="modelValue"
      @input="$emit('update:modelValue', $event.target.value)"
    />
    <button class="btn btn-outline-secondary" type="button">
      <i class="fas fa-search"></i>
    </button>
  </div>
</template>
