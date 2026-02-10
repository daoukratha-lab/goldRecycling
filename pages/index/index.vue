<template>
  <view class="page">

    <!-- Banner -->
    <swiper class="banner" autoplay circular indicator-dots>
      <swiper-item>
        <image src="/static/banner.jpg" mode="aspectFill"></image>
      </swiper-item>
    </swiper>

    <!-- 回收方式 -->
    <view class="recycle-methods">
      <view class="method" hover-class="method-hover" @tap="toOnline">
        <view class="icon-wrapper">
          <image src="/static/icons/online.png" mode="widthFix"></image>
        </view>
        <text>线上回收</text>
      </view>
      <view class="method" hover-class="method-hover">
        <view class="icon-wrapper">
          <image src="/static/icons/home.png" mode="widthFix"></image>
        </view>
        <text>上门回收</text>
      </view>
      <view class="method" hover-class="method-hover">
        <view class="icon-wrapper">
          <image src="/static/icons/store.png" mode="widthFix"></image>
        </view>
        <text>门店回收</text>
      </view>
    </view>

    <!-- 今日金价 -->
    <view class="price-card">
      <text class="title">今日黄金回收价</text>
      <text class="price">¥ 486.50 / 克</text>

      <!-- 立即卖出按钮 -->
      <button class="sell-btn" hover-class="btn-hover" @tap="sellNow">立即卖出</button>
    </view>

    <!-- 功能按钮 -->
    <view class="actions">
      <view
        class="btn"
        :class="{ active: currentBtn === 'gold' }"
        data-type="gold"
        >
        黄金价格
      </view>
		<!-- @tap="switchType" -->
      <view
        class="btn"
        :class="{ active: currentBtn === 'silver' }"
        data-type="silver"
        >
        白银价格
      </view>
    
      <view
        class="btn"
        :class="{ active: currentBtn === 'platinum' }"
        data-type="platinum"
        >
        铂金价格
      </view>
    </view>

    <!-- 底部说明 -->
    <view class="tips">
      <text>✔ 当日实时报价</text>
      <text>✔ 上门回收</text>
      <text>✔ 现结不压价</text>
    </view>

  </view>
</template>

<script>
export default {
  data() {
    return {
      currentBtn: 'gold' // 默认高亮黄金回收
    }
  },
  methods: {
    sellNow() {
      // 点击立即卖出跳转页面或者触发操作
      wx.showToast({
        title: '卖出功能待实现',
        icon: 'none'
      });
    },
	switchType(e) {
	      this.currentBtn = e.currentTarget.dataset.type
	},
	toOnline(){
		uni.navigateTo({
			url: '/pages/index/online'
		  })
	}
  }
}
</script>

<style>
.page {
  background-color: #f5f5f5;
  min-height: 100vh;
  padding-bottom: 40rpx;
}

/* Banner */
.banner {
  height: 350rpx;
}
.banner image {
  width: 100%;
  height: 100%;
  border-bottom-left-radius: 30rpx;
  border-bottom-right-radius: 30rpx;
}

/* 回收方式模块 */
.recycle-methods {
  position: relative;
  top: 20rpx; /* 半悬浮高度 */
  margin: 0 20rpx 30rpx;
  padding: 40rpx 0;
  z-index: 10;
  background-color: #fff;
  border-radius: 24rpx;
  box-shadow: 0 10rpx 25rpx rgba(0,0,0,0.1);
  display: flex;
  justify-content: space-around;
}

.recycle-methods .method {
  display: flex;
  flex-direction: column;
  align-items: center;
  width: 25%;
}

.recycle-methods .icon-wrapper {
  width: 100rpx;
  height: 100rpx;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 6rpx 15rpx rgba(0,0,0,0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 12rpx;
  transition: transform 0.2s;
}

.recycle-methods .method text {
  font-size: 28rpx;
  color: #333;
  font-weight: 500;
  text-align: center;
}

.method-hover .icon-wrapper {
  transform: scale(0.95);
}

/* 今日金价 */
.price-card {
  margin: 30rpx;
  background: #fff;
  border-radius: 24rpx;
  padding: 40rpx 20rpx;
  text-align: center;
  box-shadow: 0 10rpx 25rpx rgba(0,0,0,0.1);
  position: relative;
}

.price-card .title {
  font-size: 30rpx;
  color: #666;
}
.price-card .price {
  font-size: 56rpx;
  color: #D4AF37;
  font-weight: bold;
  margin-top: 12rpx;
}

/* 立即卖出按钮 */
.sell-btn {
  margin-top: 30rpx;
  width: 80%;
  background-color: #FFD700;
  color: #fff;
  font-size: 32rpx;
  font-weight: bold;
  border-radius: 20rpx;
  height: 80rpx;
  line-height: 80rpx;
  text-align: center;
  display: block;
  margin-left: auto;
  margin-right: auto;
  box-shadow: 0 10rpx 25rpx rgba(212,175,55,0.4);
}

/* 功能按钮 */
.actions {
  display: flex;
  gap: 20rpx;
  padding: 0 30rpx;
  margin-top: 20rpx;
}

.btn {
  flex: 1;
  border-radius: 20rpx;
  text-align: center;
  padding: 30rpx 0;
  font-size: 32rpx;
  font-weight: 500;
  background: #fff;
  color: #333;
  box-shadow: 0 6rpx 15rpx rgba(0,0,0,0.05);
  transition: all 0.2s ease-in-out;
}

/* 点击按钮高亮黄色 */
.btn.active {
  background-color: #FFD700;
  color: #fff;
  transform: scale(1.05);
  box-shadow: 0 10rpx 25rpx rgba(212,175,55,0.4);
}

/* 底部说明 */
.tips {
  margin: 40rpx 30rpx 0;
  color: #999;
  font-size: 24rpx;
  display: flex;
  justify-content: space-between;
}
</style>
