<template>
  <section>
    <img :src="picture" width="auto" :height="size">
    <h1>ชื่อผู้น้อย : {{get_fullname()}}</h1>
    <h1>อายุ {{ age }} ปี</h1>
    <p>ที่อยู่ <span v-html="address"></span></p>
    <a :href="social" target="_blank">Instagram</a>
  </section>
</template>

<script>
export default {
  name: "App",
  data(){
    return{
      first_name:"Maho",
      last_name:"Shojin",
      age:500,
      address:"<i>บางประกง</i>",
      picture:"data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAOEAAADhCAMAAAAJbSJIAAAAeFBMVEVSpDUAAABUqjcRJApUpzZNoDGH12Quax0rZRxwslEpYx0gTRRJlC+H1WF+zVszciJ4wFcdRxNuvk0IDAYlVxlMmzEpYR0iShlXrzNXpjpwrk4vcCM2cSJarD0jWheG0WEhXxQRHguK3mR+0VgXKRGCzF4nThwfQhmDGwiAAAACU0lEQVR4nO3d3W7iMBRF4ZA6kBkaMkyHQNpS+t/3f8POPcdinyrGjrS++2yxhITUFIeqAgAAAAAAAAAAAAAAAAAAAACgaEFWwuwP7NqVqg+jODqGXl5td0n7/hcO7W9VLa/W8mY7XKFQ5ijUR9MXbteqvaNwL69uExeG24VO/lQIR8fqbdrPGleh4z2kkMLpUEhhBIUUTohCCiMopHBCFFIYQSGFE6KQwggKKZwQhRRGUEjhhCikMIJCCidEIYURFF6xsPIUHkKtCQdPYdrAavwlu3947DWPD/f6rPpVsp86LmXdk/oFsfap02ePqQs72elZ/YbY8HzSZ5MXbnTrf6q1YzV1YdXIdo6Pj50+mzrQoXEUlvS6dRRSWD4KKSwfhRSWj0IKy0chhSUJo3UU0vUXsDUwJj9NKQsr8/aLo9C8flVS4WDcQRscheb15RSGqrfuG7reQ+v6viomsf7cb899OQq/jOv3n/q/BVKrXxwxupeCCm+SFN5QeD0UUkhhfhRSSGF+FFJIYX4UUkhhfhRSSGF+FFJIYX4UUkhhfhRSSGF+FFJIYX6Rwj+6mRa+yqcmX+daqJ6bPM218E0+Nfk208JaPjVpn1afQaH8Cx6zLdQHKMyNwssDFOZG4eUBCnOj8PIAhblReHmAwtwihQf5ryf7WV/lFIbwvrgz6L8sF6zLF+/pf7BSFT7Muy/66wvmHZ2PcgKbzfL89S07x0RnDWyaYhIb+3Fr+vHlxn7gW0Hnn/+arjmQWmM85Mw7cT5Q0FsIAAAAAAAAAAAAAAAm8Q1Dk3T8qbpjAgAAAABJRU5ErkJggg==",
      size:50,
      social:"https://www.instagram.com/dsaft_lighttortoise_knight/"
    }
  },
  methods:{
    get_fullname(){
      return `${this.first_name} ${this.last_name}`
    }
  }
}
</script>

<style></style>