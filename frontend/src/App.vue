<template>
  <div class="page-wrap">
    <header class="header">
      <h1>Blockchain Visualization</h1>
      <div class="node-status">
        <span>当前节点:</span>
        <span class="p2p-port">P2P {{ currentNodePort }}</span>
        <span class="dot"></span>
        <span>已连接</span>
      </div>
    </header>

    <div class="node-select-bar">
      <span>可用节点:</span>
      <div class="node-tag" v-for="(p, i) in peers" :key="i" @click="switchNode(p)">
        节点 {{ getPortFromPeer(p) }}
        <span class="block-count">{{ nodeBlockMap.get(p) ?? 0 }} 区块</span>
      </div>
      <button class="btn-refresh-peers" @click="fetchPeers">刷新节点</button>
    </div>

    <div class="control-bar">
      <button class="btn-refresh-chain" @click="fetchChain">Refresh Chain</button>
      <label class="auto-check">
        <input v-model="autoRefresh" type="checkbox" />
        Auto Refresh (4s)
      </label>
    </div>

    <div class="chain-container">
      <div class="block-card" v-for="(block, index) in blocks" :key="index">
        <div class="block-head">
          <span class="block-index">#{{ block.index }}</span>
          <span class="block-time">{{ formatTime(block.timestamp) }}</span>
        </div>
        <div class="block-body">
          <div class="row">
            <span class="label">Hash:</span>
            <span class="hash-val">{{ block.hash }}</span>
          </div>
          <div class="row">
            <span class="label">Prev Hash:</span>
            <span class="hash-val">{{ block.prevHash }}</span>
          </div>
          <div class="row">
            <span class="label">Data:</span>
            <span>{{ block.data }}</span>
          </div>
          <div class="row">
            <span class="label">Nonce:</span>
            <span>{{ block.nonce }}</span>
          </div>
        </div>
      </div>
      <div class="arrow" v-if="blocks.length > 1" v-for="(_,i) in blocks.length-1" :key="i">↓</div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, watch, onUnmounted } from 'vue'
import axios from 'axios'

const baseUrl = ref('http://127.0.0.1:3001')
const blocks = ref([])
const peers = ref([])
const currentNodePort = ref('3939')
const autoRefresh = ref(false)
const nodeBlockMap = new Map()
let timer = null

const fetchChain = async () => {
  try {
    const res = await axios.get(`${baseUrl.value}/blocks`)
    blocks.value = res.data
  } catch (e) {
    console.error('获取区块链失败', e)
  }
}
const fetchPeers = async () => {
  try {
    const res = await axios.get(`${baseUrl.value}/peers`)
    peers.value = res.data
    for(const p of peers.value){
      try {
        const url = `http://${p.split(':')[0]}:${p.split(':')[1]}`
        const info = await axios.get(`${url}/nodeInfo`)
        nodeBlockMap.set(p, info.data.blockCount)
      }catch(err){
        nodeBlockMap.set(p, 0)
      }
    }
  } catch (e) {
    console.error('获取节点失败', e)
  }
}
const switchNode = (peerStr) => {
  const [host,port] = peerStr.split(':')
  baseUrl.value = `http://${host}:${port}`
  currentNodePort.value = port
  fetchChain()
}
const getPortFromPeer = (s)=>{
  return s.split(':')[1]
}
const formatTime = (ts)=>{
  if(!ts) return ''
  const d = new Date(ts)
  return d.toLocaleString()
}

watch(autoRefresh, (val)=>{
  if(val){
    timer = setInterval(()=>{
      fetchChain()
      fetchPeers()
    },4000)
  }else{
    clearInterval(timer)
  }
})
onMounted(()=>{
  fetchChain()
  fetchPeers()
})
onUnmounted(()=>{
  clearInterval(timer)
})
</script>

<style scoped>
.page-wrap {
  max-width: 1100px;
  margin: 0 auto;
  padding: 24px;
  font-family: system-ui, sans-serif;
  background: #f7f8fa;
  min-height: 100vh;
}
.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom:20px;
}
.header h1 {
  font-size:24px;
  font-weight:600;
  color:#222;
  margin:0;
}
.node-status{
  display:flex;
  gap:10px;
  align-items:center;
}
.dot{
  width:10px;height:10px;
  background:#28c76f;
  border-radius:50%;
}
.node-select-bar{
  display:flex;
  gap:12px;
  align-items:center;
  background:#fff;
  padding:16px 20px;
  border-radius:10px;
  box-shadow:0 2px 8px #00000012;
  margin-bottom:16px;
}
.node-tag{
  padding:8px 14px;
  background:#666;
  color:white;
  border-radius:6px;
  cursor:pointer;
  display:flex;
  flex-direction:column;
  align-items:center;
  min-width:90px;
}
.node-tag:nth-child(3){
  background:#7950f2;
}
.block-count{
  font-size:12px;
  opacity:0.9;
}
.btn-refresh-peers{
  margin-left:auto;
  padding:8px 14px;
  background:#3b82f6;
  color:white;
  border:none;
  border-radius:6px;
  cursor:pointer;
}
.control-bar{
  display:flex;
  gap:16px;
  align-items:center;
  margin-bottom:20px;
}
.btn-refresh-chain{
  padding:7px 14px;
  background:#228be6;
  color:white;
  border:none;
  border-radius:6px;
  cursor:pointer;
}
.auto-check{
  display:flex;
  gap:6px;
  align-items:center;
}
.chain-container{
  display:flex;
  flex-direction:column;
  align-items:center;
  gap:0;
}
.block-card{
  width:100%;
  max-width:720px;
  background:white;
  border-radius:12px;
  overflow:hidden;
  box-shadow:0 3px 12px #00000016;
}
.block-head{
  display:flex;
  justify-content:space-between;
  padding:10px 16px;
  background: linear-gradient(90deg,#4c6ef5,#7950f2);
  color:white;
  font-weight:500;
}
.block-body{
  padding:16px 20px;
}
.row{
  margin:8px 0;
  display:flex;
}
.label{
  width:80px;
  color:#444;
}
.hash-val{
  color:#d97706;
  word-break:break-all;
}
.arrow{
  font-size:22px;
  color:#999;
  margin:6px 0;
}
</style>