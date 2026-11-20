.blockchain-container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Inter', sans-serif;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  border-bottom: 1px solid #eee;
  padding-bottom: 20px;
}

.header-right {
  display: flex;
  align-items: center;
  gap: 20px;
}

h1 {
  margin: 0;
  color: #2c3e50;
  font-size: 24px;
}

.node-info {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 6px 12px;
  background: #f8f9fa;
  border-radius: 6px;
}

.node-info .label {
  font-size: 13px;
  color: #666;
}

.current-node {
  font-weight: 600;
  color: #667eea;
  font-family: 'Roboto Mono', monospace;
}

.node-selector-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
  padding: 15px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  border: 1px solid #e8e8e8;
  gap: 15px;
  flex-wrap: wrap;
}

.selector-left {
  display: flex;
  align-items: center;
  gap: 12px;
  flex: 1;
  flex-wrap: wrap;
}

.selector-left .label {
  font-size: 14px;
  color: #666;
  font-weight: 500;
}

.node-btn {
  padding: 8px 14px;
  border: 2px solid #e0e0e0;
  /* background: white; */
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2px;
}

.node-btn:hover {
  border-color: #667eea;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.2);
}

.node-btn.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-color: #667eea;
  color: greenyellow;
  box-shadow: 0 4px 15px rgba(102, 126, 234, 0.4);
}
.node-id {
  font-size: 13px;
  font-weight: 600;
}

.node-blocks {
  font-size: 11px;
  opacity: 0.8;
}

.no-nodes, .discovering {
  font-size: 13px;
  color: #999;
  font-style: italic;
  padding: 8px 12px;
}

.discovering {
  color: #667eea;
}

.refresh-nodes-btn {
  padding: 8px 16px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 13px;
  transition: all 0.3s ease;
  white-space: nowrap;
}

.refresh-nodes-btn:hover:not(:disabled) {
  background: #5568d3;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.refresh-nodes-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}


.status {
  display: flex;
  align-items: center;
  font-size: 14px;
  color: #666;
}

.status-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  margin-right: 8px;
  background-color: #ccc;
}

.status-dot.online {
  background-color: #42b983;
  box-shadow: 0 0 8px rgba(66, 185, 131, 0.5);
}

.status-dot.offline {
  background-color: #ff4757;
}

.controls {
  margin-bottom: 30px;
  display: flex;
  gap: 20px;
  align-items: center;
}

.refresh-btn {
  background-color: #3498db;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.refresh-btn:hover {
  background-color: #2980b9;
}

.chain-display {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.block-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 100%;
}

.block-card {
  background: white;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  width: 100%;
  max-width: 600px;
  overflow: hidden;
  transition: transform 0.2s;
  border: 1px solid #f0f0f0;
}

.block-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.12);
}

.block-header {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 12px 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.block-index {
  font-weight: bold;
  font-size: 18px;
}

.block-time {
  font-size: 12px;
  opacity: 0.9;
}

.block-body {
  padding: 20px;
}

.data-row {
  display: flex;
  margin-bottom: 10px;
  font-size: 14px;
  line-height: 1.5;
}

.data-row:last-child {
  margin-bottom: 0;
}

.label {
  width: 100px;
  color: #888;
  flex-shrink: 0;
}

.value {
  color: #333;
  font-family: 'Roboto Mono', monospace;
  word-break: break-all;
}

.data-content {
  font-weight: bold;
  color: #2c3e50;
}

.hash {
  color: #e67e22;
}

.chain-link {
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #ccc;
  font-size: 24px;
}

.empty-state {
  text-align: center;
  padding: 40px;
  color: #999;
  font-style: italic;
}