<template>
  <view class="page">

    <!-- 页面标题 -->
    <!-- <view class="title">黄金门店列表</view> -->

    <!-- 门店列表 -->
    <view class="store-list">
      <view class="store-item" v-for="store in storeList" :key="store.id">
        <view class="store-header">
          <text class="store-name">{{ store.name }}</text>
          <text class="store-distance">{{ store.distance }} km</text>
        </view>
        <view class="store-info">
          <text>地址: {{ store.address }}</text>
          <text>电话: {{ store.phone }}</text>
          <text>营业时间: {{ store.hours }}</text>
        </view>
        <view class="store-btns">
          <view class="btn call" @click="callStore(store.phone)">拨打电话</view>
          <view class="btn map" @click="openMap(store)">查看地图</view>
        </view>
      </view>
    </view>

  </view>
</template>

<script>
export default {
  data() {
    return {
      storeList: [
        { id: 1, name: '黄金门店A', address: '北京市朝阳区XX路100号', phone: '010-12345678', hours: '9:00 - 21:00', distance: 1.2, latitude: 39.9042, longitude: 116.4074 },
        { id: 2, name: '黄金门店B', address: '上海市浦东新区YY路200号', phone: '021-87654321', hours: '10:00 - 20:00', distance: 3.5, latitude: 31.2304, longitude: 121.4737 },
        { id: 3, name: '黄金门店C', address: '广州市天河区ZZ路50号', phone: '020-13579246', hours: '9:30 - 22:00', distance: 5.8, latitude: 23.1291, longitude: 113.2644 }
      ]
    }
  },
  methods: {
    // 拨打电话
    callStore(phone) {
      wx.makePhoneCall({ phoneNumber: phone });
    },
    // 打开地图
    openMap(store) {
      wx.openLocation({
        latitude: store.latitude,
        longitude: store.longitude,
        name: store.name,
        address: store.address,
        scale: 18
      });
    }
  }
}
</script>

<style>
.page {
  background-color: #f5f5f5;
  min-height: 100vh;
  padding: 30rpx;
}

/* 页面标题 */
.title {
  font-size: 36rpx;
  font-weight: bold;
  color: #333;
  margin-bottom: 20rpx;
  text-align: center;
}

/* 门店列表 */
.store-list {
  display: flex;
  flex-direction: column;
  gap: 20rpx;
}

/* 单个门店样式 */
.store-item {
  background-color: #fff;
  border-radius: 20rpx;
  padding: 20rpx;
  box-shadow: 0 6rpx 12rpx rgba(0,0,0,0.05);
}

.store-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 10rpx;
}

.store-name {
  font-size: 32rpx;
  font-weight: bold;
  color: #333;
}

.store-distance {
  font-size: 28rpx;
  color: #999;
}

.store-info text {
  display: block;
  font-size: 28rpx;
  color: #666;
  margin-bottom: 6rpx;
}

.store-btns {
  display: flex;
  gap: 20rpx;
  margin-top: 10rpx;
}

.btn {
  flex: 1;
  text-align: center;
  padding: 20rpx 0;
  border-radius: 12rpx;
  font-size: 28rpx;
  font-weight: 500;
  color: #fff;
}

.btn.call {
  background-color: #FFD700; /* 黄金色 */
}

.btn.map {
  background-color: #108ee9; /* 蓝色 */
}
</style>
