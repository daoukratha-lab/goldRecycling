<template>
  <view class="page">

    <!-- 上传实物图 -->
    <view class="card">
      <view class="card-title">上传实物图</view>
      <view class="card-sub">请上传清晰的实物照片（最多5张）</view>

      <view class="img-list">
        <!-- 已上传图片 -->
        <view v-for="(img, index) in images" :key="index" class="img-item">
          <image :src="img" mode="aspectFill" class="img" @tap="previewImage(index)" />
          <view class="delete-btn" @tap.stop="deleteImage(index)">×</view>
        </view>

        <!-- 上传按钮始终显示 -->
        <view class="img-item img-add" @tap="chooseImage">
          <text class="add-icon">+</text>
        </view>
      </view>
    </view>

    <!-- 认证信息 -->
    <view class="card">
      <view class="card-title">认证信息</view>

      <view class="info-item" @tap="goAuth">
        <text>实名认证</text>
        <text class="status">请认证 ></text>
      </view>

      <view class="info-item" @tap="goAccount">
        <text>收款账户</text>
        <text class="status">请选择 ></text>
      </view>

      <view class="info-item" @tap="goAgreement">
        <text>确认协议</text>
        <text class="status">请确认 ></text>
      </view>
    </view>

    <!-- 温馨提示 -->
    <view class="tips-card">
      <view class="tips-title">温馨提示</view>
      <view class="tips-item">• 实物图片将作为检测与纠纷依据</view>
      <view class="tips-item">• 实际回收价格以检测结果为准</view>
      <view class="tips-item">• 请勿夹带其他贵重物品寄出</view>
      <view class="tips-item">• 包裹签收后将进入检测流程</view>
    </view>

    <!-- 底部操作 -->
    <view class="bottom-bar">
      <view class="bottom-text">完成认证后可进入下一步</view>
      <view class="next-btn" :class="{ active: canNext }" @tap="goNext">
        下一步
      </view>
    </view>

  </view>
</template>

<script>
export default {
  data() {
    return {
      images: []
    }
  },
  computed: {
    canNext() {
      return this.images.length > 0
    }
  },
  methods: {
    // 选择图片，最多 5 张
    chooseImage() {
      if (this.images.length >= 5) {
        uni.showToast({ title: '最多只能上传5张图片', icon: 'none' })
        return
      }
      uni.chooseImage({
        count: 5 - this.images.length,
        success: res => {
          this.images = this.images.concat(res.tempFilePaths)
        }
      })
    },
    previewImage(index) {
      uni.previewImage({
        current: this.images[index],
        urls: this.images
      })
    },
    deleteImage(index) {
      uni.showModal({
        title: '删除图片',
        content: '确定要删除这张图片吗？',
        success: res => {
          if(res.confirm) {
            this.images.splice(index,1)
          }
        }
      })
    },
    goAuth() {
      uni.navigateTo({ url: '/pages/auth/index' })
    },
    goAccount() {
      uni.navigateTo({ url: '/pages/account/index' })
    },
    goAgreement() {
      uni.navigateTo({ url: '/pages/agreement/index' })
    },
    goNext() {
      if (!this.canNext) {
        uni.showToast({ title: '请先上传实物图片', icon: 'none' })
        return
      }
      uni.navigateTo({ url: '/pages/postage/index' })
    }
  }
}
</script>

<style>
.page {
  background: #F7F7F7;
  padding-bottom: 160rpx;
}
.card {
  background: #fff;
  margin: 20rpx;
  padding: 30rpx;
  border-radius: 16rpx;
}
.card-title {
  font-size: 30rpx;
  font-weight: bold;
  margin-bottom: 10rpx;
}
.card-sub {
  font-size: 24rpx;
  color: #999;
  margin-bottom: 20rpx;
}
.img-list {
  display: flex;
  flex-wrap: wrap;
  margin-top: 10rpx;
}
.img-item {
  width: 140rpx;
  height: 140rpx;
  margin-right: 16rpx;
  margin-bottom: 16rpx;
  border-radius: 12rpx;
  overflow: hidden;
  position: relative;
  flex-shrink: 0;
}
.img-add {
  border: 2rpx dashed #FFA500;
  display: flex;
  align-items: center;
  justify-content: center;
}
.add-icon {
  font-size: 60rpx;
  color: #FFA500;
}
.img-item .img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.delete-btn {
  position: absolute;
  top: -10rpx;
  right: -10rpx;
  width: 36rpx;
  height: 36rpx;
  background: #FFA500;
  color: #fff;
  text-align: center;
  line-height: 36rpx;
  border-radius: 50%;
  font-size: 28rpx;
  z-index: 10;
}
.info-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24rpx 0;
  border-bottom: 1rpx solid #eee;
  font-size: 28rpx;
}
.status {
  color: #999;
}
.tips-card {
  background: #fff;
  margin: 20rpx;
  padding: 30rpx;
  border-radius: 16rpx;
}
.tips-title {
  font-weight: bold;
  font-size: 28rpx;
  margin-bottom: 12rpx;
}
.tips-item {
  font-size: 24rpx;
  color: #666;
  margin-bottom: 8rpx;
}
.bottom-bar {
  position: fixed;
  bottom: 0;
  left: 0;
  right: 0;
  background: #fff;
  padding: 20rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.bottom-text {
  font-size: 24rpx;
  color: #999;
  margin-bottom: 12rpx;
}
.next-btn {
  width: 650rpx;
  height: 88rpx;
  line-height: 88rpx;
  text-align: center;
  border-radius: 44rpx;
  background: #ccc;
  color: #fff;
  font-size: 30rpx;
}
.next-btn.active {
  background: #FFA500;
}
</style>
