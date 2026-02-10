<template>
  <view class="page">

    <!-- 顶部个人信息 -->
    <view class="profile-card">
      <image class="avatar" :src="user.avatar" mode="aspectFill"></image>
      <view class="user-info">
        <text class="username">{{ user.name }}</text>
        <text class="userid">ID: {{ user.id }}</text>
      </view>
    </view>

    <!-- 我的订单 -->
    <view class="section order-section">
      <view class="section-header">
        <text class="section-title">我的订单</text>
        <text class="view-all" @click="viewAllOrders">查看全部 ></text>
      </view>
      <view class="order-status">
        <view class="status-item" v-for="(status,index) in orderStatus" :key="index" @click="openOrder(status.key)">
          <view class="status-count">{{ status.count }}</view>
          <view class="status-name">{{ status.label }}</view>
        </view>
      </view>
    </view>

    <!-- 功能列表 -->
    <view class="section menu-section">
      <view class="section-item" v-for="(item,index) in menuList" :key="index" @click="openMenu(item.key)">
        <view class="item-left">
          <image class="item-icon" :src="item.icon" mode="widthFix"></image>
          <text class="item-title">{{ item.label }}</text>
        </view>
        <text class="arrow">></text>
      </view>
    </view>

  </view>
</template>

<script>
export default {
  data() {
    return {
      user: {
        name: '张三',
        id: '100001',
        avatar: '/static/avatar.png'
      },
      orderStatus: [
        { key: 'pending_send', label: '待寄出', count: 2 },
        { key: 'pending_confirm', label: '待确认', count: 1 },
        { key: 'completed', label: '已完成', count: 5 },
        { key: 'cancelled', label: '已取消', count: 0 }
      ],
      menuList: [
        { key: 'account', label: '收款账户设置', icon: '/static/icons/account.png' },
        { key: 'info', label: '完善个人信息', icon: '/static/icons/info.png' },
        { key: 'address', label: '地址管理', icon: '/static/icons/address.png' }
      ]
    }
  },
  methods: {
    viewAllOrders() {
      wx.navigateTo({ url: '/pages/orders/index' });
    },
    openOrder(statusKey) {
      wx.navigateTo({ url: `/pages/orders/index?status=${statusKey}` });
    },
    openMenu(key) {
      switch(key) {
        case 'account':
          wx.navigateTo({ url: '/pages/account/index' });
          break;
        case 'info':
          wx.navigateTo({ url: '/pages/profile/index' });
          break;
        case 'address':
          wx.navigateTo({ url: '/pages/address/index' });
          break;
      }
    }
  }
}
</script>

<style>
.page {
  background-color: #f5f5f5;
  min-height: 100vh;
  padding: 0 20rpx 40rpx;
}

/* 顶部个人信息卡片 */
.profile-card {
  background: linear-gradient(135deg,#FFD700,#FFB800);
  padding: 50rpx 30rpx;
  border-radius: 30rpx;
  display: flex;
  align-items: center;
  margin: 20rpx 0;
  box-shadow: 0 15rpx 30rpx rgba(0,0,0,0.15);
}

.avatar {
  width: 120rpx;
  height: 120rpx;
  border-radius: 50%;
  margin-right: 30rpx;
  border: 4rpx solid #fff;
}

.user-info .username {
  font-size: 36rpx;
  font-weight: bold;
  color: #fff;
}

.user-info .userid {
  font-size: 24rpx;
  color: #fff;
  margin-top: 10rpx;
}

/* 我的订单模块 */
.section {
  background-color: #fff;
  border-radius: 24rpx;
  margin-bottom: 20rpx;
  padding: 30rpx;
  box-shadow: 0 8rpx 20rpx rgba(0,0,0,0.08);
}

.section-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30rpx;
}

.section-title {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
}

.view-all {
  font-size: 26rpx;
  color: #999;
}

/* 订单状态 */
.order-status {
  display: flex;
  justify-content: space-between;
}

.status-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  flex: 1;
  background-color: #FFF8DC;
  border-radius: 20rpx;
  padding: 20rpx 0;
  margin: 0 5rpx;
  box-shadow: 0 6rpx 12rpx rgba(0,0,0,0.08);
  transition: all 0.2s ease;
}

.status-item:hover {
  transform: translateY(-4rpx);
}

.status-count {
  font-size: 32rpx;
  font-weight: bold;
  color: #FFD700;
}

.status-name {
  font-size: 26rpx;
  color: #666;
  margin-top: 8rpx;
}

/* 功能列表 */
.menu-section .section-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 25rpx 0;
  border-bottom: 1rpx solid #f0f0f0;
  transition: all 0.2s ease;
}

.menu-section .section-item:last-child {
  border-bottom: none;
}

.item-left {
  display: flex;
  align-items: center;
}

.item-icon {
  width: 50rpx;
  height: 50rpx;
  margin-right: 20rpx;
}

.item-title {
  font-size: 30rpx;
  color: #333;
}

.arrow {
  font-size: 28rpx;
  color: #999;
}
</style>
