<template>
    <view :class="theme_view">
        <view class="group-list">
            <!-- 头部信息 -->
            <view class="header bg-white padding-main margin-bottom-main">
                <view class="group-info text-center">
                    <view class="group-status bg-main-light cr-main text-size-xs padding-horizontal-sm padding-vertical-xs round dis-inline-block margin-bottom-sm">{{ group_info.status_text }}</view>
                    <view class="group-title text-size-lg fw-b margin-bottom-sm">{{ group_info.title }}</view>
                    <view class="group-progress margin-bottom-sm">
                        <view class="progress-bar bg-grey-e round oh">
                            <view class="progress-fill bg-main round" :style="'width:' + progress_percent + '%'"></view>
                        </view>
                        <view class="progress-text flex-row jc-sb margin-top-xs">
                            <text class="cr-grey text-size-xs">已参团 {{ group_info.join_count }}人</text>
                            <text class="cr-grey text-size-xs">目标 {{ group_info.target_count }}人</text>
                        </view>
                    </view>
                    <view class="group-price">
                        <text class="cr-main text-size-sm">团购价 </text>
                        <text class="cr-main text-size-lg fw-b">{{ currency_symbol }}{{ group_info.price }}</text>
                    </view>
                </view>
            </view>

            <!-- 参团人员列表 -->
            <view class="member-list bg-white padding-main">
                <view class="list-title flex-row align-c jc-sb margin-bottom-main">
                    <text class="text-size-md fw-b">参团人员</text>
                    <text class="cr-grey text-size-sm">共 {{ member_list.length }} 人</text>
                </view>

                <!-- 团长 -->
                <view v-if="leader_info.id" class="leader-item flex-row align-c padding-main border-radius-main bg-grey-f5 margin-bottom-main">
                    <view class="leader-tag bg-main cr-white text-size-xs padding-horizontal-xs padding-vertical-xs round margin-right-sm">团长</view>
                    <image class="avatar circle margin-right-sm" :src="leader_info.avatar" mode="aspectFill"></image>
                    <view class="info flex-1">
                        <view class="name text-size-md fw-b">{{ leader_info.name }}</view>
                        <view class="time cr-grey text-size-xs margin-top-xs">{{ leader_info.time }} 开团</view>
                    </view>
                    <view class="count cr-main text-size-sm fw-b">{{ leader_info.buy_count }}件</view>
                </view>

                <!-- 团员列表 -->
                <view class="member-items">
                    <view v-for="(item, index) in member_list" :key="index" class="member-item flex-row align-c padding-vertical-main br-b-e">
                        <image class="avatar circle margin-right-sm" :src="item.avatar" mode="aspectFill"></image>
                        <view class="info flex-1">
                            <view class="name text-size-sm">{{ item.name }}</view>
                            <view class="time cr-grey text-size-xs margin-top-xs">{{ item.time }} 参团</view>
                        </view>
                        <view class="count cr-base text-size-sm">{{ item.buy_count }}件</view>
                    </view>
                </view>

                <!-- 加载更多 -->
                <view v-if="member_list.length > 0" class="load-more text-center padding-vertical-main">
                    <text class="cr-grey text-size-xs">—— 已经到底了 ——</text>
                </view>

                <!-- 空数据 -->
                <view v-if="member_list.length === 0" class="no-data text-center padding-vertical-lg">
                    <iconfont name="icon-empty" size="80rpx" color="#ddd"></iconfont>
                    <view class="cr-grey text-size-sm margin-top-sm">暂无参团人员</view>
                </view>
            </view>

            <!-- 底部操作栏 -->
            <view class="bottom-action bg-white padding-main flex-row jc-sb align-c">
                <view class="left-info flex-1">
                    <view class="cr-base text-size-sm">还差 <text class="cr-main fw-b">{{ remain_count }}</text> 人成团</view>
                    <view class="cr-grey text-size-xs margin-top-xs">{{ countdown_text }}</view>
                </view>
                <view class="right-btn">
                    <view class="join-btn bg-main cr-white padding-horizontal-lg padding-vertical-sm border-radius-main text-size-md" @tap="join_group">参与团购</view>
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
    
    export default {
        data() {
            return {
                theme_view: app.globalData.get_theme_value_view(),
                currency_symbol: app.globalData.currency_symbol(),
                group_info: {
                    id: 1,
                    title: '超值团购 - 精选好物团购活动',
                    status: 1,
                    status_text: '团购进行中',
                    join_count: 45,
                    target_count: 50,
                    price: '99.00',
                    end_time: '2024-12-31 23:59:59'
                },
                leader_info: {
                    id: 1,
                    name: '张三',
                    avatar: 'https://via.placeholder.com/100/f5f5f5/666?text=Leader',
                    time: '2024-03-13 10:00:00',
                    buy_count: 2
                },
                member_list: [
                    {
                        id: 2,
                        name: '李四',
                        avatar: 'https://via.placeholder.com/100/f5f5f5/666?text=User1',
                        time: '2024-03-13 10:05:00',
                        buy_count: 1
                    },
                    {
                        id: 3,
                        name: '王五',
                        avatar: 'https://via.placeholder.com/100/f5f5f5/666?text=User2',
                        time: '2024-03-13 10:10:00',
                        buy_count: 3
                    },
                    {
                        id: 4,
                        name: '赵六',
                        avatar: 'https://via.placeholder.com/100/f5f5f5/666?text=User3',
                        time: '2024-03-13 10:15:00',
                        buy_count: 1
                    },
                    {
                        id: 5,
                        name: '钱七',
                        avatar: 'https://via.placeholder.com/100/f5f5f5/666?text=User4',
                        time: '2024-03-13 10:20:00',
                        buy_count: 2
                    },
                    {
                        id: 6,
                        name: '孙八',
                        avatar: 'https://via.placeholder.com/100/f5f5f5/666?text=User5',
                        time: '2024-03-13 10:25:00',
                        buy_count: 1
                    }
                ],
                timer: null,
                countdown_text: '剩余 23:59:59'
            };
        },

        components: {
            componentCommon
        },

        computed: {
            progress_percent() {
                const percent = (this.group_info.join_count / this.group_info.target_count) * 100;
                return percent > 100 ? 100 : percent;
            },
            remain_count() {
                return this.group_info.target_count - this.group_info.join_count;
            }
        },

        onLoad(params) {
            // 调用公共事件方法
            app.globalData.page_event_onload_handle(params);
            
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
            // 启动倒计时
            startCountdown() {
                let totalSeconds = 24 * 60 * 60 - 1;
                
                this.timer = setInterval(() => {
                    if (totalSeconds <= 0) {
                        clearInterval(this.timer);
                        this.countdown_text = '团购已结束';
                        return;
                    }
                    
                    totalSeconds--;
                    const hours = Math.floor(totalSeconds / 3600);
                    const minutes = Math.floor((totalSeconds % 3600) / 60);
                    const seconds = totalSeconds % 60;
                    
                    this.countdown_text = `剩余 ${hours < 10 ? '0' + hours : hours}:${minutes < 10 ? '0' + minutes : minutes}:${seconds < 10 ? '0' + seconds : seconds}`;
                }, 1000);
            },

            // 参与团购
            join_group() {
                uni.showToast({
                    title: '参与团购成功',
                    icon: 'success'
                });
            }
        }
    };
</script>

<style>
    @import './group.css';
</style>
