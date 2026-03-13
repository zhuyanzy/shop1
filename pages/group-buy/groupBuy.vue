<template>
    <view :class="theme_view">
        <view class="page">
            <component-nav-back :propTitle="title"></component-nav-back>
            <view class="padding-horizontal-main">
                <view class="goods-photo bg-white oh pr border-radius-main spacing-mb">
                    <swiper :indicator-dots="true" :autoplay="true" :circular="true" class="swiper">
                        <block v-for="(item, index) in goods.photos" :key="index">
                            <swiper-item>
                                <image class="swiper-item wh-auto" :src="item" mode="aspectFill"></image>
                            </swiper-item>
                        </block>
                    </swiper>
                </view>
                <view class="goods-base-content border-radius-main bg-white spacing-mb">
                    <view class="padding-main">
                        <view class="goods-title-content oh">
                            <view class="goods-title">
                                <text class="va-m text-size">{{ goods.title }}</text>
                            </view>
                        </view>
                        <view class="cr-grey text-size-xs margin-top-sm">
                            <text>团购价：</text>
                            <text class="cr-main text-size-md fw-b">{{ currency_symbol }}{{ goods.price }}</text>
                            <text class="cr-grey margin-left-sm">原价：{{ currency_symbol }}{{ goods.original_price }}</text>
                        </view>
                    </view>
                    <view class="br-t padding-main">
                        <view class="text-size-xs flex-row jc-sb">
                            <view>
                                <text class="cr-grey">剩余</text>
                                <text class="cr-main padding-left-sm">{{ goods.inventory }}</text>
                                <text class="cr-grey">件</text>
                            </view>
                            <view>
                                <text class="cr-grey">已团</text>
                                <text class="cr-main padding-left-sm">{{ goods.sales_count }}</text>
                                <text class="cr-grey">件</text>
                            </view>
                        </view>
                    </view>
                </view>
                <view class="goods-base-content border-radius-main bg-white spacing-mb">
                    <view class="padding-main">
                        <view class="text-size-sm fw-b margin-bottom-sm">团购说明</view>
                        <view class="cr-grey text-size-xs">
                            <text>· 拼团人数：{{ goods.group_count }}人成团</text>
                            <view class="margin-top-xs">· 团购有效期：{{ goods.valid_time }}</view>
                            <view class="margin-top-xs">· 成团后24小时内发货</view>
                        </view>
                    </view>
                </view>
                <view class="goods-base-content border-radius-main bg-white spacing-mb">
                    <view class="padding-main">
                        <view class="text-size-sm fw-b margin-bottom-sm">商品详情</view>
                        <view class="cr-grey text-size-xs">
                            <rich-text :nodes="goods.content"></rich-text>
                        </view>
                    </view>
                </view>
            </view>
            <view class="fixed bottom-0 left-0 right-0 bg-white padding-horizontal-main padding-vertical-sm bs-t">
                <view class="flex-row jc-sb align-c">
                    <view class="flex-1">
                        <text class="cr-grey text-size-xs">当前已有</text>
                        <text class="cr-main fw-b"> {{ group_list.length }} </text>
                        <text class="cr-grey text-size-xs">人参与团购</text>
                    </view>
                    <view class="btn bg-main cr-white padding-horizontal-lg padding-vertical-sm border-radius-main cp" @tap="go_group">
                        立即团购
                    </view>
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

    var static_url = app.globalData.get_static_url('common');
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                static_url: static_url,
                title: '团购详情',
                currency_symbol: app.globalData.get_config('config.common_currency_symbol') || '￥',
                goods: {
                    title: '精选商品团购 - 限量特价',
                    price: '99.00',
                    original_price: '199.00',
                    inventory: 100,
                    sales_count: 50,
                    group_count: 3,
                    valid_time: '2026-03-20 23:59:59',
                    photos: [
                        'https://picsum.photos/600/400?random=1',
                        'https://picsum.photos/600/400?random=2',
                        'https://picsum.photos/600/400?random=3'
                    ],
                    content: '<p>这是商品详情内容，包含商品的详细介绍、规格参数、使用说明等信息。</p><p>本商品品质保证，团购期间享受超值优惠！</p>'
                },
                group_list: [
                    {id: 1, avatar: 'https://picsum.photos/100/100?random=1', nickname: '用户A', time: '2小时前'},
                    {id: 2, avatar: 'https://picsum.photos/100/100?random=2', nickname: '用户B', time: '3小时前'},
                    {id: 3, avatar: 'https://picsum.photos/100/100?random=3', nickname: '用户C', time: '5小时前'},
                ]
            };
        },

        components: {
            componentCommon,
            componentNavBack
        },

        onLoad(params) {
            app.globalData.page_event_onload_handle(params);
        },

        onShow() {
            app.globalData.page_event_onshow_handle();
        },

        methods: {
            go_group() {
                uni.navigateTo({
                    url: '/pages/group-buy/group'
                });
            }
        }
    }
</script>
<style>
</style>
