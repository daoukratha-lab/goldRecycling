<template>
  <view class="page">

    <!-- 表头 -->
    <view class="table-header">
      <view class="col">商品</view>
      <view class="col">回收</view>
      <view class="col">销售</view>
      <view class="col">高/低</view>
    </view>

    <!-- 表格内容 -->
    <view class="table-body">
      <view 
        class="table-row" 
        v-for="item in metalList" 
        :key="item.id"
      >
        <view class="col">{{ item.name }}</view>
        <view class="col">{{ item.recyclePrice }}</view>
        <view class="col">{{ item.salePrice }}</view>
        <view class="col col-highlow">
          <text class="high">{{ item.high }}</text>
          <text class="low">{{ item.low }}</text>
        </view>
      </view>
    </view>

    <!-- 底部说明 -->
    <view class="tips">
      <view>✔ 数据仅供参考</view>
      <view>✔ 实时行情请咨询门店</view>
    </view>

  </view>
</template>

<script>
export default {
  data() {
    return {
      metalList: [
        { id: 1, name: '黄金', recyclePrice: '486.50', salePrice: '488.00', high: '490.00', low: '480.00' },
        { id: 2, name: '白银', recyclePrice: '6.80', salePrice: '6.95', high: '7.10', low: '6.50' },
        { id: 3, name: '铂金', recyclePrice: '320.50', salePrice: '325.00', high: '330.00', low: '315.00' }
      ]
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

/* 表格头 */
.table-header {
  display: flex;
  background-color: #FFD700;
  border-radius: 12rpx;
  font-weight: bold;
  color: #fff;
}

/* 每列固定宽度 */
.col {
  width: 25%;       /* 每列固定为 25% 宽度 */
  text-align: center; /* 文字居中 */
  line-height: 60rpx;
  font-size: 28rpx;
}

/* 表格内容 */
.table-body {
  margin-top: 10rpx;
}

.table-row {
  display: flex;
  background-color: #fff;
  margin-bottom: 10rpx;
  border-radius: 12rpx;
  box-shadow: 0 6rpx 12rpx rgba(0,0,0,0.05);
  height: 60rpx;
  align-items: center;  /* 垂直居中 */
}
.col-highlow {
  display: flex;
  flex-direction: column;  /* 垂直排列 */
  align-items: center;     /* 居中对齐 */
  justify-content: center;
  line-height: 32rpx;
}
.high {
  color: #FF4D4F; /* 高价红色 */
  font-weight: bold;
  font-size: 28rpx;
}

.low {
  color: #52C41A; /* 低价绿色 */
  font-weight: bold;
  font-size: 28rpx;
}

/* 底部说明 */
.tips {
  margin-top: 30rpx;
  color: #999;
  font-size: 24rpx;
  display: flex;
  justify-content: space-between;
}
</style>
