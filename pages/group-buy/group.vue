<template>
    <view :class="theme_view">
        <view class="page">
            <component-nav-back propTitle="团购列表"></component-nav-back>
            <view class="padding-horizontal-main">
                <view class="goods-base-content border-radius-main bg-white spacing-mb margin-top-main">
                    <view class="padding-main">
                        <view class="text-size-sm fw-b tc margin-bottom-lg">
                            <text>还差</text>
                            <text class="cr-main text-size-md fw-b"> {{ need_count }} </text>
                            <text>人即可成团</text>
                        </view>
                        <view class="countdown-content tc padding-main border-radius-main bg-grey-f">
                            <text class="cr-grey">剩余时间：</text>
                            <component-countdown :propHour="23" :propMinute="59" :propSecond="59"></component-countdown>
                        </view>
                    </view>
                </view>
                <view class="goods-base-content border-radius-main bg-white spacing-mb">
                    <view class="padding-main">
                        <view class="text-size-sm fw-b margin-bottom-main">参与团购的成员 ({{ group_list.length }}人)</view>
                        <block v-for="(item, index) in group_list" :key="index">
                            <view class="flex-row jc-sb align-c padding-vertical-sm" :class="index > 0 ? 'br-t' : ''">
                                <view class="flex-row align-c">
                                    <image class="circle" :src="item.avatar" mode="aspectFill" style="width: 80rpx; height: 80rpx;"></image>
                                    <view class="margin-left-lg">
                                        <view class="text-size-sm">{{ item.nickname }}</view>
                                        <view class="cr-grey text-size-xs margin-top-xs">{{ item.time }} 参与</view>
                                    </view>
                                </view>
                                <view v-if="item.is_leader" class="cr-main text-size-xs padding-horizontal-sm padding-vertical-xs border-radius-sm bg-main-light">
                                    团长
                                </view>
                            </view>
                        </block>
                    </view>
                </view>
                <view class="goods-base-content border-radius-main bg-white spacing-mb">
                    <view class="padding-main">
                        <view class="text-size-sm fw-b margin-bottom-sm">团购商品信息</view>
                        <view class="flex-row align-c">
                            <image :src="goods.photos[0]" mode="aspectFill" style="width: 120rpx; height: 120rpx; border-radius: 10rpx;"></image>
                            <view class="margin-left-lg flex-1">
                                <view class="text-size-sm single-text">{{ goods.title }}</view>
                                <view class="margin-top-sm">
                                    <text class="cr-main text-size-md fw-b">{{ currency_symbol }}{{ goods.price }}</text>
                                    <text class="cr-grey text-size-xs margin-left-sm line-through">{{ currency_symbol }}{{ goods.original_price }}</text>
                                </view>
                            </view>
                        </view>
                    </view>
                </view>
            </view>
            <view class="fixed bottom-0 left-0 right-0 bg-white padding-horizontal-main padding-vertical-sm bs-t">
                <view class="btn bg-main cr-white padding-vertical-sm border-radius-main tc cp" @tap="join_group">
                    我要参团
                </view>
            </view>
        </view>
        <component-common ref="common"></component-common>
    </view>
</template>
<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentNavBack from '@/components/nav-back/nav-back';
    import componentCountdown from '@/components/countdown/countdown';

    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                currency_symbol: app.globalData.get_config('config.common_currency_symbol') || '￥',
                need_count: 2,
                goods: {
                    title: '精选商品团购 - 限量特价',
                    price: '99.00',
                    original_price: '199.00',
                    photos: [
                        'https://picsum.photos/600/400?random=1'
                    ]
                },
                group_list: [
                    {id: 1, avatar: 'https://picsum.photos/100/100?random=1', nickname: '团长大大', time: '2小时前', is_leader: true},
                    {id: 2, avatar: 'https://picsum.photos/100/100?random=2', nickname: '用户A', time: '3小时前', is_leader: false},
                    {id: 3, avatar: 'https://picsum.photos/100/100?random=3', nickname: '用户B', time: '5小时前', is_leader: false},
                    {id: 4, avatar: 'https://picsum.photos/100/100?random=4', nickname: '用户C', time: '昨天', is_leader: false},
                    {id: 5, avatar: 'https://picsum.photos/100/100?random=5', nickname: '用户D', time: '昨天', is_leader: false},
                ]
            };
        },

        components: {
            componentCommon,
            componentNavBack,
            componentCountdown
        },

        onLoad(params) {
            app.globalData.page_event_onload_handle(params);
        },

        onShow() {
            app.globalData.page_event_onshow_handle();
        },

        methods: {
            join_group() {
                uni.showToast({
                    title: '参团成功！',
                    icon: 'success'
                });
            }
        }
    }
</script>
<style>
    .bg-main-light {
        background-color: rgba(255, 68, 68, 0.1);
    }
</style>
