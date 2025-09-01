<template>
  <div class="social-livelihood">
    <div class="page-header">
      <h1 class="page-title">社会民生</h1>
      <p class="page-description">数字化社会民生服务管理平台</p>
    </div>
    
    <div class="content-container">
      <div class="placeholder-content">
        <div class="placeholder-icon">
          <icon-user-group class="icon" />
        </div>
        <h2>社会民生</h2>
        <p>内容正在开发中...</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { IconUserGroup } from '@arco-design/web-vue/es/icon'
</script>

<style scoped>
.social-livelihood {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
  min-height: calc(100vh - 80px);
}

.page-header {
  text-align: center;
  margin-bottom: 40px;
}

.page-title {
  font-size: 32px;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 12px;
  background: linear-gradient(45deg, #4facfe 0%, #00f2fe 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.page-description {
  font-size: 16px;
  color: #666;
  margin: 0;
}

.content-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 500px;
}

.placeholder-content {
  text-align: center;
  padding: 60px 40px;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 16px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(79, 172, 254, 0.2);
}

.placeholder-icon {
  margin-bottom: 24px;
}

.placeholder-icon .icon {
  font-size: 64px;
  color: #4facfe;
  opacity: 0.6;
}

.placeholder-content h2 {
  font-size: 24px;
  color: #333;
  margin-bottom: 12px;
  font-weight: 600;
}

.placeholder-content p {
  font-size: 16px;
  color: #666;
  margin: 0;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .social-livelihood {
    padding: 15px;
  }
  
  .page-title {
    font-size: 24px;
  }
  
  .placeholder-content {
    padding: 40px 20px;
  }
  
  .placeholder-icon .icon {
    font-size: 48px;
  }
  
  .placeholder-content h2 {
    font-size: 20px;
  }
}
</style>
