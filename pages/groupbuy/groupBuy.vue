<template>
    <view :class="theme_view">
        <view class="groupbuy-detail">
            <view class="padding-horizontal-main padding-top-main">
                <view class="bg-white border-radius-main padding-main spacing-mb">
                    <view class="title fw-b text-size-lg cr-black spacing-mb">{{ groupBuyData.title }}</view>
                    <view class="group-info flex-row jc-sb align-c">
                        <view class="flex-row align-c">
                            <text class="cr-grey text-size-sm">已参团：</text>
                            <text class="cr-red fw-b text-size-md">{{ groupBuyData.joinCount }}</text>
                            <text class="cr-grey text-size-sm">人</text>
                        </view>
                        <view class="flex-row align-c">
                            <text class="cr-grey text-size-sm">目标人数：</text>
                            <text class="cr-main fw-b text-size-md">{{ groupBuyData.targetCount }}</text>
                            <text class="cr-grey text-size-sm">人</text>
                        </view>
                    </view>
                    <view class="progress-bar margin-top-sm">
                        <view class="progress-bg">
                            <view class="progress-active" :style="'width:' + progressPercent + '%'"></view>
                        </view>
                        <text class="cr-grey text-size-xs margin-left-sm">{{ progressPercent }}%</text>
                    </view>
                </view>

                <view class="bg-white border-radius-main padding-main spacing-mb">
                    <view class="section-title fw-b text-size-md cr-black spacing-mb">商品团购详情</view>
                    <view class="goods-info flex-row">
                        <image class="goods-image border-radius-main" :src="groupBuyData.goodsImage" mode="aspectFill"></image>
                        <view class="goods-content flex-1 margin-left-main">
                            <view class="goods-name cr-black text-size-sm single-text">{{ groupBuyData.goodsName }}</view>
                            <view class="goods-price margin-top-sm">
                                <text class="cr-red text-size-lg fw-b">¥{{ groupBuyData.groupPrice }}</text>
                                <text class="cr-grey text-size-xs margin-left-sm text-delete">¥{{ groupBuyData.originalPrice }}</text>
                            </view>
                            <view class="goods-desc cr-grey text-size-xs margin-top-sm">{{ groupBuyData.goodsDesc }}</view>
                        </view>
                    </view>
                </view>

                <view class="bg-white border-radius-main padding-main spacing-mb">
                    <view class="section-title fw-b text-size-md cr-black spacing-mb">商品详情</view>
                    <view class="detail-content">
                        <view class="detail-item flex-row spacing-mb" v-for="(item, index) in groupBuyData.detailList" :key="index">
                            <view class="detail-label cr-grey text-size-sm">{{ item.label }}</view>
                            <view class="detail-value cr-black text-size-sm flex-1">{{ item.value }}</view>
                        </view>
                    </view>
                    <view class="detail-images margin-top-main">
                        <image class="detail-img wh-auto border-radius-main spacing-mb" v-for="(img, index) in groupBuyData.detailImages" :key="index" :src="img" mode="widthFix"></image>
                    </view>
                </view>

                <view class="bg-white border-radius-main padding-main spacing-mb">
                    <view class="section-title fw-b text-size-md cr-black spacing-mb">团购规则</view>
                    <view class="rule-content">
                        <view class="rule-item flex-row align-c spacing-mb-sm" v-for="(rule, index) in groupBuyData.rules" :key="index">
                            <view class="rule-icon bg-main cr-white text-size-xs round tc margin-right-sm">{{ index + 1 }}</view>
                            <text class="cr-grey text-size-sm">{{ rule }}</text>
                        </view>
                    </view>
                </view>
            </view>

            <view class="bottom-btn bg-white padding-main flex-row jc-sb align-c">
                <view class="price-info">
                    <text class="cr-grey text-size-sm">团购价：</text>
                    <text class="cr-red text-size-xl fw-b">¥{{ groupBuyData.groupPrice }}</text>
                </view>
                <button class="group-btn bg-main cr-white round text-size-md" @tap="joinGroupBuy">立即团购</button>
            </view>
        </view>

        <component-common ref="common"></component-common>
    </view>
</template>

<script>
const app = getApp();
import componentCommon from '@/components/common/common';

export default {
    data() {
        return {
            theme_view: app.globalData.get_theme_value_view(),
            groupBuyData: {
                id: 1,
                title: '限时特惠！苹果iPhone 15 Pro Max团购活动',
                goodsName: 'Apple iPhone 15 Pro Max 256GB 原色钛金属',
                goodsImage: '/static/images/common/goods.png',
                goodsDesc: '全新A17 Pro芯片，钛金属设计，4800万像素主摄',
                groupPrice: '8999.00',
                originalPrice: '9999.00',
                joinCount: 156,
                targetCount: 200,
                detailList: [
                    { label: '品牌：', value: 'Apple/苹果' },
                    { label: '型号：', value: 'iPhone 15 Pro Max' },
                    { label: '存储：', value: '256GB' },
                    { label: '颜色：', value: '原色钛金属' },
                    { label: '屏幕：', value: '6.7英寸超视网膜XDR显示屏' },
                    { label: '芯片：', value: 'A17 Pro芯片' }
                ],
                detailImages: [
                    '/static/images/common/goods.png',
                    '/static/images/common/goods.png'
                ],
                rules: [
                    '团购活动时间为7天，到期后自动结束',
                    '达到目标人数即可成团，未达到将自动退款',
                    '每位用户限购1件',
                    '团购成功后7天内发货'
                ]
            }
        };
    },
    components: {
        componentCommon
    },
    computed: {
        progressPercent() {
            return Math.min(100, Math.round((this.groupBuyData.joinCount / this.groupBuyData.targetCount) * 100));
        }
    },
    onLoad(params) {
        app.globalData.page_event_onload_handle(params);
    },
    onShow() {
        app.globalData.page_event_onshow_handle();
        if ((this.$refs.common || null) != null) {
            this.$refs.common.on_show();
        }
    },
    methods: {
        joinGroupBuy() {
            uni.navigateTo({
                url: '/pages/groupbuy/group?id=' + this.groupBuyData.id
            });
        }
    }
};
</script>

<style scoped>
.groupbuy-detail {
    padding-bottom: 120rpx;
}

.section-title {
    padding-left: 20rpx;
    border-left: 6rpx solid #e22c08;
}

.goods-image {
    width: 200rpx;
    height: 200rpx;
}

.progress-bar {
    display: flex;
    align-items: center;
}

.progress-bg {
    flex: 1;
    height: 12rpx;
    background-color: #eee;
    border-radius: 6rpx;
    overflow: hidden;
}

.progress-active {
    height: 100%;
    background: linear-gradient(to right, #ff6034, #e22c08);
    border-radius: 6rpx;
}

.text-delete {
    text-decoration: line-through;
}

.detail-img {
    width: 100%;
}

.rule-icon {
    width: 36rpx;
    height: 36rpx;
    line-height: 36rpx;
}

.bottom-btn {
    position: fixed;
    bottom: 0;
    left: 0;
    right: 0;
    z-index: 10;
    box-shadow: 0 -2rpx 10rpx rgba(0, 0, 0, 0.1);
}

.group-btn {
    min-width: 240rpx;
    padding: 20rpx 40rpx;
}
</style>
