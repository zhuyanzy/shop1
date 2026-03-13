<template>
    <view :class="theme_view">
        <view class="padding-main">
            <view class="bg-white border-radius-main padding-main spacing-mb">
                <view class="fw-b text-size-lg spacing-mb">{{ groupBuyData.title }}</view>
                <view class="flex-row align-c">
                    <text class="cr-red text-size-xl fw-b">{{ currency_symbol }}{{ groupBuyData.price }}</text>
                    <text class="cr-grey text-size-xs margin-left-sm text-delete">{{ currency_symbol }}{{ groupBuyData.original_price }}</text>
                    <text class="cr-red text-size-xs margin-left-sm">已团{{ groupBuyData.sales_count }}件</text>
                </view>
            </view>

            <view class="bg-white border-radius-main padding-main spacing-mb">
                <view class="spacing-nav-title">
                    <text class="text-wrapper title-left-border">商品团购详情</text>
                </view>
                <view class="group-info">
                    <view class="flex-row align-c spacing-mb">
                        <text class="cr-grey">团购人数：</text>
                        <text class="cr-main fw-b">{{ groupBuyData.min_people }}人成团</text>
                    </view>
                    <view class="flex-row align-c spacing-mb">
                        <text class="cr-grey">团购时间：</text>
                        <text class="cr-main">{{ groupBuyData.start_time }} 至 {{ groupBuyData.end_time }}</text>
                    </view>
                    <view class="flex-row align-c">
                        <text class="cr-grey">团购规则：</text>
                        <text class="cr-base">{{ groupBuyData.rule }}</text>
                    </view>
                </view>
            </view>

            <view class="bg-white border-radius-main padding-main spacing-mb">
                <view class="spacing-nav-title">
                    <text class="text-wrapper title-left-border">商品详情</text>
                </view>
                <view class="goods-detail">
                    <image class="wh-auto border-radius-main spacing-mb" :src="groupBuyData.images" mode="widthFix"></image>
                    <view class="cr-base text-size-sm">{{ groupBuyData.description }}</view>
                </view>
            </view>

            <view class="bg-white border-radius-main padding-main">
                <view class="spacing-nav-title">
                    <text class="text-wrapper title-left-border">团购成员</text>
                    <text class="cr-grey text-size-xs margin-left-sm">({{ groupMembers.length }}人已参团)</text>
                </view>
                <view class="member-list">
                    <block v-for="(item, index) in groupMembers" :key="index">
                        <view class="member-item flex-row align-c spacing-mb">
                            <image class="avatar circle" :src="item.avatar" mode="aspectFill"></image>
                            <view class="flex-1 flex-width margin-left-sm">
                                <view class="cr-base single-text">{{ item.nickname }}</view>
                                <view class="cr-grey text-size-xs">{{ item.join_time }}</view>
                            </view>
                            <view v-if="item.is_leader" class="leader-tag cr-white text-size-xs">团长</view>
                        </view>
                    </block>
                </view>
            </view>
        </view>

        <view class="bottom-fixed bg-white padding-main">
            <button type="default" class="bg-main cr-white round text-size wh-auto" @tap="join_group_event">立即团购</button>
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
                currency_symbol: app.globalData.currency_symbol(),
                groupBuyData: {
                    id: 1,
                    title: '精选商品团购特惠',
                    price: '99.00',
                    original_price: '199.00',
                    sales_count: 128,
                    min_people: 3,
                    start_time: '2026-03-10 10:00',
                    end_time: '2026-03-20 22:00',
                    rule: '邀请好友一起拼团，满3人即可成团享受优惠价格',
                    images: '/static/images/common/goods.png',
                    description: '这是一款精选商品，品质优良，价格实惠。团购活动期间，邀请好友一起拼团，满3人即可成团享受超值优惠价格。商品支持7天无理由退换，品质有保障。'
                },
                groupMembers: [
                    { id: 1, nickname: '小明', avatar: '/static/images/common/user.png', join_time: '2026-03-13 10:30', is_leader: true },
                    { id: 2, nickname: '小红', avatar: '/static/images/common/user.png', join_time: '2026-03-13 11:20', is_leader: false },
                    { id: 3, nickname: '小刚', avatar: '/static/images/common/user.png', join_time: '2026-03-13 12:15', is_leader: false },
                    { id: 4, nickname: '小美', avatar: '/static/images/common/user.png', join_time: '2026-03-13 14:00', is_leader: false },
                    { id: 5, nickname: '小李', avatar: '/static/images/common/user.png', join_time: '2026-03-13 15:30', is_leader: false }
                ]
            };
        },

        components: {
            componentCommon
        },

        onLoad(params) {
            app.globalData.page_event_onload_handle(params);
        },

        onShow() {
            app.globalData.page_event_onshow_handle();
        },

        methods: {
            join_group_event() {
                uni.navigateTo({
                    url: '/pages/group/group'
                });
            }
        }
    };
</script>

<style>
    .group-info {
        padding: 20rpx 0;
    }
    .goods-detail image {
        min-height: 200rpx;
    }
    .member-list .avatar {
        width: 80rpx;
        height: 80rpx;
    }
    .leader-tag {
        background: linear-gradient(135deg, #ff6b6b, #ff8e53);
        padding: 4rpx 16rpx;
        border-radius: 20rpx;
    }
    .bottom-fixed {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        z-index: 10;
        box-shadow: 0 -2rpx 10rpx rgba(0, 0, 0, 0.1);
    }
</style>
