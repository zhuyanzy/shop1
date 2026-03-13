<template>
    <view :class="theme_view">
        <view class="groupbuy-detail">
            <!-- 顶部图片 -->
            <view class="goods-image pr">
                <image class="wh-auto dis-block" :src="goods_detail.images" mode="widthFix"></image>
                <view class="back-btn pa" @tap="back_event">
                    <iconfont name="icon-arrow-left" size="40rpx" color="#fff"></iconfont>
                </view>
            </view>

            <!-- 商品信息 -->
            <view class="goods-info bg-white padding-main">
                <view class="groupbuy-tag bg-main cr-white text-size-xs padding-horizontal-sm padding-vertical-xs round dis-inline-block margin-bottom-sm">团购</view>
                <view class="goods-title text-size-lg fw-b margin-bottom-sm">{{ goods_detail.title }}</view>
                <view class="goods-desc cr-grey text-size-sm margin-bottom-main" v-if="goods_detail.simple_desc">{{ goods_detail.simple_desc }}</view>
                
                <!-- 价格信息 -->
                <view class="price-info flex-row align-e">
                    <view class="groupbuy-price">
                        <text class="cr-main text-size-xs">{{ currency_symbol }}</text>
                        <text class="cr-main text-size-xxl fw-b">{{ goods_detail.groupbuy_price }}</text>
                        <text class="cr-main text-size-xs">/件</text>
                    </view>
                    <view class="original-price margin-left-lg">
                        <text class="cr-grey-9 text-size-sm text-line-through">原价 {{ currency_symbol }}{{ goods_detail.original_price }}</text>
                    </view>
                </view>

                <!-- 团购信息 -->
                <view class="groupbuy-info margin-top-main padding-main border-radius-main bg-grey-f5">
                    <view class="flex-row jc-sb align-c margin-bottom-sm">
                        <text class="cr-grey text-size-sm">已团人数</text>
                        <text class="cr-base text-size-sm fw-b">{{ goods_detail.groupbuy_count }}人</text>
                    </view>
                    <view class="flex-row jc-sb align-c margin-bottom-sm">
                        <text class="cr-grey text-size-sm">最低成团人数</text>
                        <text class="cr-base text-size-sm fw-b">{{ goods_detail.min_group_num }}人</text>
                    </view>
                    <view class="flex-row jc-sb align-c">
                        <text class="cr-grey text-size-sm">剩余时间</text>
                        <view class="flex-row align-c">
                            <component-countdown :propHour="countdown.hours" :propMinute="countdown.minutes" :propSecond="countdown.seconds"></component-countdown>
                        </view>
                    </view>
                </view>
            </view>

            <!-- 商品详情 -->
            <view class="goods-detail bg-white padding-main margin-top-main">
                <view class="detail-title text-size-md fw-b margin-bottom-main">商品详情</view>
                <view class="detail-content">
                    <mp-html :content="goods_detail.content || '<p>暂无商品详情</p>'" />
                </view>
            </view>

            <!-- 底部按钮 -->
            <view class="bottom-btn bg-white padding-main flex-row jc-sb align-c">
                <view class="price-info flex-1">
                    <text class="cr-main text-size-sm">{{ currency_symbol }}</text>
                    <text class="cr-main text-size-xl fw-b">{{ goods_detail.groupbuy_price }}</text>
                    <text class="cr-grey-9 text-size-xs text-line-through margin-left-sm">{{ currency_symbol }}{{ goods_detail.original_price }}</text>
                </view>
                <view class="btn-group flex-row">
                    <view class="group-btn bg-main cr-white padding-horizontal-lg padding-vertical-sm border-radius-main text-size-md margin-right-sm" @tap="go_group_list">查看团购</view>
                    <view class="buy-btn bg-main cr-white padding-horizontal-lg padding-vertical-sm border-radius-main text-size-md" @tap="go_group_buy">立即团购</view>
                </view>
            </view>
        </view>

        <!-- 公共组件 -->
        <component-common ref="common"></component-common>
    </view>
</template>

<script>
    const app = getApp();
    import componentCommon from '@/components/common/common';
    import componentCountdown from '@/components/countdown/countdown';
    
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                currency_symbol: app.globalData.currency_symbol(),
                goods_detail: {
                    id: 1,
                    title: '超值团购商品 - 精选好物',
                    simple_desc: '品质保证，团购更优惠',
                    images: 'https://via.placeholder.com/750x400/f5f5f5/666?text=GroupBuy+Goods',
                    groupbuy_price: '99.00',
                    original_price: '199.00',
                    groupbuy_count: 128,
                    min_group_num: 50,
                    content: '<p>这是商品的详细描述内容。</p><p>团购商品品质保证，价格优惠，欢迎参与团购！</p><p>商品特点：</p><ul><li>品质优良</li><li>价格实惠</li><li>售后保障</li></ul>'
                },
                countdown: {
                    hours: '23',
                    minutes: '59',
                    seconds: '59'
                },
                timer: null
            };
        },

        components: {
            componentCommon,
            componentCountdown
        },

        onLoad(params) {
            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);
            
            // 如果有传入商品ID，可以在这里根据ID加载对应数据
            if (params.id) {
                // 这里可以根据id加载不同的商品数据
                console.log('商品ID:', params.id);
            }
            
            // 启动倒计时
            this.startCountdown();
        },

        onShow() {
            // 调用公共事件方法
            app.globalData.page_event_onshow_handle();
            
            // 公共onshow事件
            if ((this.$refs.common || null) != null) {
                this.$refs.common.on_show({object: this, method: 'init'});
            }
        },

        onUnload() {
            // 清除定时器
            if (this.timer) {
                clearInterval(this.timer);
            }
        },

        methods: {
            // 返回上一页
            back_event() {
                uni.navigateBack();
            },

            // 启动倒计时
            startCountdown() {
                let totalSeconds = 24 * 60 * 60 - 1; // 24小时倒计时
                
                this.timer = setInterval(() => {
                    if (totalSeconds <= 0) {
                        clearInterval(this.timer);
                        return;
                    }
                    
                    totalSeconds--;
                    const hours = Math.floor(totalSeconds / 3600);
                    const minutes = Math.floor((totalSeconds % 3600) / 60);
                    const seconds = totalSeconds % 60;
                    
                    this.countdown = {
                        hours: hours < 10 ? '0' + hours : hours.toString(),
                        minutes: minutes < 10 ? '0' + minutes : minutes.toString(),
                        seconds: seconds < 10 ? '0' + seconds : seconds.toString()
                    };
                }, 1000);
            },

            // 跳转到团购人员列表
            go_group_list() {
                uni.navigateTo({
                    url: '/pages/plugins/groupbuy/group/group'
                });
            },

            // 立即团购
            go_group_buy() {
                uni.navigateTo({
                    url: '/pages/plugins/groupbuy/group/group'
                });
            }
        }
    };
</script>

<style>
    @import './detail.css';
</style>
