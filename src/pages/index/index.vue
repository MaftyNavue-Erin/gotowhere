<script lang="ts" setup>
import { onMounted, ref } from 'vue'

definePage({
  style: {
    navigationBarTitleText: '首页',
    navigationStyle: 'custom',
    navigationBarBackgroundColor: '#667eea',
  },
})

// 系统状态栏高度
const statusBarHeight = ref(0)
const customNavHeight = ref(44)

// 响应式数据
const features = ref([
  {
    icon: 'location-filled',
    title: '智能定位',
    desc: '毫秒级精准定位，随时掌握位置信息',
    color: '#FF6B6B',
    gradient: 'linear-gradient(135deg, #FF6B6B 0%, #FF8E53 100%)',
  },
  {
    icon: 'map',
    title: '路径规划',
    desc: 'AI智能算法，为您规划最佳出行路线',
    color: '#4ECDC4',
    gradient: 'linear-gradient(135deg, #4ECDC4 0%, #44A08D 100%)',
  },
  {
    icon: 'search',
    title: '周边探索',
    desc: '发现身边精彩，探索未知的美好世界',
    color: '#45B7D1',
    gradient: 'linear-gradient(135deg, #45B7D1 0%, #96C93D 100%)',
  },
  {
    icon: 'star-filled',
    title: '收藏分享',
    desc: '珍藏美好记忆，与好友分享精彩时刻',
    color: '#F39C12',
    gradient: 'linear-gradient(135deg, #F39C12 0%, #E74C3C 100%)',
  },
])

const quickActions = ref([
  { icon: 'map-pin-ellipse', title: '查看地图', color: '#FF6B6B' },
  { icon: 'search', title: '搜索地点', color: '#4ECDC4' },
  { icon: 'location-filled', title: '我的位置', color: '#45B7D1' },
  { icon: 'star-filled', title: '我的收藏', color: '#F39C12' },
])

// 生命周期
onMounted(() => {
  // 获取系统信息
  const systemInfo = uni.getSystemInfoSync()
  statusBarHeight.value = systemInfo.statusBarHeight || 20
  // 根据平台设置导航栏高度
  customNavHeight.value = systemInfo.platform === 'ios' ? 44 : 48
})

// 方法
function handleStartExplore() {
  uni.showToast({
    title: '🚀 即将开启探索之旅！',
    icon: 'none',
    duration: 2000,
  })
}

function handleViewMap() {
  uni.showToast({
    title: '🗺️ 地图功能正在开发中...',
    icon: 'none',
    duration: 2000,
  })
}

function handleQuickAction(action: string) {
  uni.showToast({
    title: `${action}功能开发中`,
    icon: 'none',
  })
}
</script>

<template>
  <view class="page-container">
    <!-- 自定义状态栏 -->
    <view class="status-bar" :style="{ height: `${statusBarHeight}px` }" />

    <!-- 自定义导航栏 -->
    <view class="custom-nav" :style="{ height: `${customNavHeight}px` }">
      <view class="nav-content">
        <text class="nav-title">GoToWhere</text>
        <text class="nav-subtitle">探索世界</text>
      </view>
    </view>

    <!-- 主内容区域 -->
    <scroll-view class="main-content" scroll-y enhanced>
      <!-- 欢迎横幅 -->
      <view class="hero-banner">
        <view class="hero-bg">
          <view class="hero-circle hero-circle-1" />
          <view class="hero-circle hero-circle-2" />
          <view class="hero-circle hero-circle-3" />
        </view>
        <view class="hero-content">
          <view class="hero-icon-wrapper">
            <uni-icons type="location-filled" size="80" color="#FFFFFF" />
          </view>
          <text class="hero-title">发现未知，探索精彩</text>
          <text class="hero-desc">让每一次出行都成为美好的冒险</text>
          <wd-button
            type="primary"
            size="large"
            round
            custom-style="background: rgba(255,255,255,0.2); border: 1px solid rgba(255,255,255,0.3); color: #fff; margin-top: 40rpx;"
            @click="handleStartExplore"
          >
            <uni-icons type="right" size="16" color="#fff" style="margin-left: 8rpx;" />
            开始探索
          </wd-button>
        </view>
      </view>

      <!-- 功能卡片 -->
      <view class="features-section">
        <view class="section-title">
          <text class="title-text">核心功能</text>
          <text class="title-desc">为您提供全方位的出行服务</text>
        </view>
        <view class="feature-cards">
          <view
            v-for="(feature, index) in features"
            :key="feature.icon"
            class="feature-card"
            :class="`feature-card-${index}`"
            @click="handleViewMap"
          >
            <view class="card-bg" :style="{ background: feature.gradient }" />
            <view class="card-content">
              <view class="card-icon">
                <uni-icons :type="feature.icon as any" size="28" color="#FFFFFF" />
              </view>
              <text class="card-title">{{ feature.title }}</text>
              <text class="card-desc">{{ feature.desc }}</text>
            </view>
          </view>
        </view>
      </view>

      <!-- 快速操作 -->
      <view class="quick-actions-section">
        <view class="section-title">
          <text class="title-text">快速操作</text>
        </view>
        <view class="quick-grid">
          <view
            v-for="action in quickActions"
            :key="action.icon"
            class="quick-item"
            @click="handleQuickAction(action.title)"
          >
            <view class="quick-icon" :style="{ backgroundColor: action.color }">
              <uni-icons :type="action.icon as any" size="24" color="#FFFFFF" />
            </view>
            <text class="quick-text">{{ action.title }}</text>
          </view>
        </view>
      </view>

      <!-- 数据统计 -->
      <view class="stats-section">
        <wd-card shadow custom-style="border-radius: 24rpx; overflow: hidden;">
          <view class="stats-header">
            <text class="stats-title">我的足迹</text>
            <text class="stats-subtitle">记录每一次精彩旅程</text>
          </view>
          <view class="stats-grid">
            <view class="stat-item">
              <text class="stat-number">0</text>
              <text class="stat-label">探索地点</text>
              <view class="stat-icon">
                <uni-icons type="location-filled" size="16" color="#FF6B6B" />
              </view>
            </view>
            <view class="stat-item">
              <text class="stat-number">0</text>
              <text class="stat-label">收藏地点</text>
              <view class="stat-icon">
                <uni-icons type="star-filled" size="16" color="#F39C12" />
              </view>
            </view>
            <view class="stat-item">
              <text class="stat-number">0km</text>
              <text class="stat-label">累计行程</text>
              <view class="stat-icon">
                <uni-icons type="map" size="16" color="#4ECDC4" />
              </view>
            </view>
          </view>
        </wd-card>
      </view>

      <!-- 底部提示 -->
      <view class="notice-section">
        <wd-notice-bar
          mode="closeable"
          text="🎉 欢迎体验 GoToWhere！更多精彩功能正在路上..."
          background="linear-gradient(135deg, #667eea 0%, #764ba2 100%)"
          color="#FFFFFF"
          custom-style="border-radius: 16rpx; margin: 0 32rpx;"
        />
      </view>

      <!-- 底部间距 -->
      <view class="bottom-spacing" />
    </scroll-view>
  </view>
</template>

<style lang="scss" scoped>
// 页面容器
.page-container {
  background: #f8f9fa;
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

// 状态栏
.status-bar {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  width: 100%;
}

// 自定义导航栏
.custom-nav {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  padding: 0 32rpx;
  position: relative;

  .nav-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    width: 100%;
  }

  .nav-title {
    font-size: 34rpx;
    font-weight: 700;
    color: #ffffff;
    letter-spacing: 2rpx;
  }

  .nav-subtitle {
    font-size: 22rpx;
    color: rgba(255, 255, 255, 0.8);
    margin-top: 4rpx;
  }
}

// 主内容区域
.main-content {
  flex: 1;
  background: #f8f9fa;
}

// 欢迎横幅
.hero-banner {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 60rpx 32rpx 80rpx;
  text-align: center;
  position: relative;
  overflow: hidden;
  margin-bottom: 40rpx;

  .hero-bg {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    overflow: hidden;
  }

  .hero-circle {
    position: absolute;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.1);

    &.hero-circle-1 {
      width: 300rpx;
      height: 300rpx;
      top: -150rpx;
      right: -100rpx;
      animation: float 6s ease-in-out infinite;
    }

    &.hero-circle-2 {
      width: 200rpx;
      height: 200rpx;
      bottom: -80rpx;
      left: -50rpx;
      animation: float 8s ease-in-out infinite reverse;
    }

    &.hero-circle-3 {
      width: 150rpx;
      height: 150rpx;
      top: 50%;
      left: -75rpx;
      animation: float 10s ease-in-out infinite;
    }
  }

  .hero-content {
    position: relative;
    z-index: 2;
  }

  .hero-icon-wrapper {
    width: 140rpx;
    height: 140rpx;
    background: rgba(255, 255, 255, 0.2);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    margin: 0 auto 40rpx;
    backdrop-filter: blur(10rpx);
    border: 2rpx solid rgba(255, 255, 255, 0.3);
  }

  .hero-title {
    display: block;
    font-size: 44rpx;
    font-weight: 700;
    color: #ffffff;
    margin-bottom: 20rpx;
    text-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.3);
    letter-spacing: 2rpx;
  }

  .hero-desc {
    display: block;
    font-size: 28rpx;
    color: rgba(255, 255, 255, 0.9);
    line-height: 1.6;
    margin-bottom: 40rpx;
  }
}

// 功能区域
.features-section {
  padding: 0 32rpx 40rpx;

  .section-title {
    margin-bottom: 40rpx;

    .title-text {
      display: block;
      font-size: 36rpx;
      font-weight: 600;
      color: #2c3e50;
      margin-bottom: 12rpx;
    }

    .title-desc {
      display: block;
      font-size: 26rpx;
      color: #7f8c8d;
      line-height: 1.4;
    }
  }

  .feature-cards {
    display: flex;
    flex-direction: column;
    gap: 24rpx;
  }

  .feature-card {
    position: relative;
    background: #ffffff;
    border-radius: 20rpx;
    overflow: hidden;
    box-shadow: 0 8rpx 32rpx rgba(0, 0, 0, 0.08);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);

    &:active {
      transform: scale(0.98);
      box-shadow: 0 4rpx 16rpx rgba(0, 0, 0, 0.12);
    }

    .card-bg {
      position: absolute;
      top: 0;
      right: 0;
      width: 120rpx;
      height: 120rpx;
      border-radius: 0 20rpx 0 100rpx;
      opacity: 0.1;
    }

    .card-content {
      padding: 32rpx;
      position: relative;
      z-index: 2;
    }

    .card-icon {
      width: 56rpx;
      height: 56rpx;
      border-radius: 12rpx;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 20rpx;
    }

    .card-title {
      display: block;
      font-size: 32rpx;
      font-weight: 600;
      color: #2c3e50;
      margin-bottom: 12rpx;
    }

    .card-desc {
      display: block;
      font-size: 26rpx;
      color: #7f8c8d;
      line-height: 1.5;
    }

    // 不同卡片的图标背景
    &.feature-card-0 .card-icon {
      background: linear-gradient(135deg, #ff6b6b 0%, #ff8e53 100%);
    }
    &.feature-card-1 .card-icon {
      background: linear-gradient(135deg, #4ecdc4 0%, #44a08d 100%);
    }
    &.feature-card-2 .card-icon {
      background: linear-gradient(135deg, #45b7d1 0%, #96c93d 100%);
    }
    &.feature-card-3 .card-icon {
      background: linear-gradient(135deg, #f39c12 0%, #e74c3c 100%);
    }
  }
}

// 快速操作
.quick-actions-section {
  padding: 0 32rpx 40rpx;

  .section-title {
    margin-bottom: 30rpx;

    .title-text {
      font-size: 36rpx;
      font-weight: 600;
      color: #2c3e50;
    }
  }

  .quick-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24rpx;
  }

  .quick-item {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding: 24rpx 12rpx;
    background: #ffffff;
    border-radius: 16rpx;
    box-shadow: 0 4rpx 20rpx rgba(0, 0, 0, 0.06);
    transition: all 0.3s ease;

    &:active {
      transform: translateY(4rpx);
      box-shadow: 0 2rpx 10rpx rgba(0, 0, 0, 0.1);
    }

    .quick-icon {
      width: 56rpx;
      height: 56rpx;
      border-radius: 16rpx;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 16rpx;
    }

    .quick-text {
      font-size: 24rpx;
      color: #2c3e50;
      font-weight: 500;
    }
  }
}

// 数据统计
.stats-section {
  padding: 0 32rpx 40rpx;

  .stats-header {
    padding: 32rpx 32rpx 24rpx;
    border-bottom: 1rpx solid #f0f0f0;

    .stats-title {
      display: block;
      font-size: 32rpx;
      font-weight: 600;
      color: #2c3e50;
      margin-bottom: 8rpx;
    }

    .stats-subtitle {
      display: block;
      font-size: 26rpx;
      color: #7f8c8d;
    }
  }

  .stats-grid {
    display: flex;
    padding: 32rpx;
    gap: 32rpx;
  }

  .stat-item {
    flex: 1;
    text-align: center;
    position: relative;

    .stat-number {
      display: block;
      font-size: 36rpx;
      font-weight: 700;
      color: #2c3e50;
      margin-bottom: 8rpx;
    }

    .stat-label {
      display: block;
      font-size: 24rpx;
      color: #7f8c8d;
      margin-bottom: 12rpx;
    }

    .stat-icon {
      position: absolute;
      top: -8rpx;
      right: -8rpx;
      width: 32rpx;
      height: 32rpx;
      background: rgba(255, 255, 255, 0.9);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2rpx 8rpx rgba(0, 0, 0, 0.1);
    }

    &:not(:last-child)::after {
      content: '';
      position: absolute;
      right: -16rpx;
      top: 50%;
      transform: translateY(-50%);
      width: 1rpx;
      height: 40rpx;
      background: #e0e6ed;
    }
  }
}

// 提示区域
.notice-section {
  padding: 0 0 40rpx;
}

// 底部间距
.bottom-spacing {
  height: 60rpx;
  padding-bottom: constant(safe-area-inset-bottom);
  padding-bottom: env(safe-area-inset-bottom);
}

// 动画
@keyframes float {
  0%,
  100% {
    transform: translateY(0) rotate(0deg);
  }
  50% {
    transform: translateY(-20rpx) rotate(5deg);
  }
}

// 响应式适配
@media (max-width: 750rpx) {
  .quick-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 20rpx;
  }

  .stats-grid {
    flex-direction: column;
    gap: 24rpx;

    .stat-item {
      &:not(:last-child)::after {
        display: none;
      }
    }
  }
}
</style>
