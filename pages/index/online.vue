<template>
  <view class="page">

    <!-- 订单进度 -->
    <view class="step-card">
      <view class="steps">
        <view
          v-for="(item,index) in steps"
          :key="index"
          class="step-item"
        >
          <view :class="['dot', index === currentStep ? 'active' : '']">
            <text v-if="index === currentStep">»</text>
          </view>
          <text :class="['step-text', index === currentStep ? 'active' : '']">
            {{ item }}
          </text>
        </view>
      </view>
    </view>

    <!-- 优势说明 -->
    <view class="advantage-card">
      <view class="adv-item" v-for="(item,index) in advantages" :key="index">
        <image :src="item.icon" class="adv-icon"></image>
        <text class="adv-title">{{ item.title }}</text>
        <text class="adv-desc">{{ item.desc }}</text>
      </view>
    </view>

    <!-- 实时金价 -->
    <view class="price-card">
      <text class="price-title">实时黄金价格</text>
      <text class="price">¥{{ goldPrice }}<text class="unit">/克</text></text>
      <text class="price-desc">黄金价格参考上交所，每10秒左右更新1次</text>
    </view>

    <!-- 估价 -->
    <view class="estimate-card">
      <text class="estimate-title">免费估价 预估到手金额</text>
      <text class="estimate-price">¥{{ totalEstimate }}</text>
      <view class="estimate-btn">检测完成 极速打款</view>
    </view>

    <!-- 回收项目 -->
    <view class="item-card">
      <view class="item-left">
        <text class="item-name">黄金饰品回收</text>
        <text class="item-desc">黄金饰品（项链、戒指、手镯, 金条等）</text>
      </view>
      <view class="item-right">
        <input
          type="number"
          v-model="weight"
          class="weight-input"
        />
        <text class="unit">克</text>
      </view>
    </view>
	
	<!-- <view class="item-card">
	  <view class="item-left">
	    <text class="item-name">黄金金条回收</text>
	    <text class="item-desc">金条回收</text>
	  </view>
	  <view class="item-right">
	    <input
	      type="number"
	      v-model.number="weight2"
	      class="weight-input"
	    />
	    <text class="unit">克</text>
	  </view>
	</view> -->
	
	<!-- 温馨提示 -->
	<view class="tips-card">
	  <view class="tips-title">温馨提示</view>
	  <view class="tips-list">
	    <view class="tips-item">• 预估金额仅供参考，最终价格以检测结果为准</view>
	    <view class="tips-item">• 回收价格不包含工艺溢价，仅按黄金克重结算</view>
	    <view class="tips-item">• 请确保填写的克数真实准确，避免影响结算</view>
	    <view class="tips-item">• 包裹寄出请勿夹带其他贵重物品</view>
	  </view>
	</view>

    <!-- 底部操作栏 -->
    <view class="bottom-bar">
      <view class="bottom-left">
        <text class="label">预估回收金额</text>
        <text class="amount">¥{{ totalEstimate }}</text>
      </view>
	  
	  <!-- :class="{ active: weight > 0 }" -->
      <view
        class="next-btn"
        :class="{ active: weight > 0 }"
        @tap="goNext"
      >
        下一步
      </view>
    </view>

  </view>
</template>

<script>
export default {
  data() {
    return {
      currentStep: 0,
      steps: [
        '填写订单','邮寄包裹','等待签收','等待检测',
        '确认报告','确认总价','正在打款','交易完成'
      ],
      advantages: [
        { icon:'/static/icon1.png', title:'不限品类', desc:'金条、首饰、K金' },
        { icon:'/static/icon2.png', title:'全程可溯', desc:'全流程数字化跟踪' },
        { icon:'/static/icon3.png', title:'省心便捷', desc:'不扣损耗 即时到账' },
        { icon:'/static/icon4.png', title:'安心可靠', desc:'损失100%赔付' }
      ],
      goldPrice: 1108.00,
      weight: '',
    }
  },
  computed:{
    totalEstimate(){
        const w = parseFloat(this.weight)
        if (isNaN(w) || w <= 0) return '0.00'
        return (this.goldPrice * w).toFixed(2)
    }
  },
  methods:{
    goNext(){
      if(this.weight <= 0){
        uni.showToast({ title:'请输入克数', icon:'none' })
        return
      }
      uni.navigateTo({
        url:'/pages/index/recycle'
      })
    }
  }
}
</script>

<style>
.page{
  background:#FFF7E6;
  min-height:100vh;
  padding-bottom:120rpx;
}

/* 步骤 */
.step-card{
  background:#FFF3CC;
  padding:20rpx;
}
.steps{
  display:flex;
  flex-wrap:wrap;
}
.step-item{
  width:25%;
  display:flex;
  align-items:center;
  margin-bottom:20rpx;
}
.dot{
  width:36rpx;
  height:36rpx;
  border-radius:50%;
  background:#ddd;
  color:#fff;
  text-align:center;
  line-height:36rpx;
  margin-right:10rpx;
}
.dot.active{
  background:#FFA500;
}
.step-text{
  font-size:22rpx;
  color:#999;
}
.step-text.active{
  color:#FFA500;
}

/* 优势 */
.advantage-card{
  background:#fff;
  margin:20rpx;
  padding:20rpx;
  border-radius:16rpx;
  display:flex;
}
.adv-item{
  flex:1;
  text-align:center;
}
.adv-icon{
  width:60rpx;
  height:60rpx;
}
.adv-title{
  font-size:26rpx;
  font-weight:bold;
  display:block;
}
.adv-desc{
  font-size:22rpx;
  color:#999;
}

/* 金价 */
.price-card{
  background:#fff;
  margin:20rpx;
  padding:30rpx;
  border-radius:16rpx;
  text-align:center;
}
.price{
  font-size:56rpx;
  color:#FFA500;
  font-weight:bold;
}
.unit{
  font-size:26rpx;
}

/* 估价 */
.estimate-card{
  background:#FFF;
  margin:20rpx;
  padding:30rpx;
  border-radius:16rpx;
  text-align:center;
}
.estimate-price{
  font-size:48rpx;
  color:#FFA500;
  font-weight:bold;
}
.estimate-btn{
  margin-top:20rpx;
  border:1rpx solid #FFA500;
  color:#FFA500;
  border-radius:30rpx;
  padding:12rpx 0;
}

/* 回收项 */
.item-card{
  background:#fff;
  margin:20rpx;
  padding:30rpx;
  border-radius:16rpx;
  display:flex;
  justify-content:space-between;
}
.item-name{
  font-size:30rpx;
  font-weight:bold;
}
.item-desc{
  font-size:22rpx;
  color:#999;
}
.weight-input{
  width:120rpx;
  border-bottom:1rpx solid #ddd;
  text-align:center;
}

/* 底部 */
.bottom-bar{
  position:fixed;
  bottom:0;
  left:0;
  right:0;
  background:#fff;
  padding:20rpx;
  display:flex;
  align-items:center;
}
.bottom-left{
  flex:1;
}
.amount{
  color:#FFA500;
  font-size:36rpx;
  font-weight:bold;
}
.next-btn{
  width:220rpx;
  height:80rpx;
  border-radius:40rpx;
  background:#ccc;
  color:#fff;
  text-align:center;
  line-height:80rpx;
}
.next-btn.active{
  background:#FFA500;
}
/* 温馨提示 */
.tips-card{
  background:#FFF;
  margin:20rpx;
  padding:30rpx;
  border-radius:16rpx;
  box-shadow:0 6rpx 18rpx rgba(0,0,0,0.05);
}

.tips-title{
  font-size:28rpx;
  font-weight:bold;
  color:#333;
  margin-bottom:16rpx;
  position:relative;
  padding-left:20rpx;
}

.tips-title::before{
  content:'';
  position:absolute;
  left:0;
  top:8rpx;
  width:6rpx;
  height:28rpx;
  background:#FFA500;
  border-radius:3rpx;
}

.tips-list{
  font-size:24rpx;
  color:#666;
  line-height:40rpx;
}

.tips-item{
  margin-bottom:8rpx;
}

</style>
