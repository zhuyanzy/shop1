<template>
    <view :class="theme_view">
        <view class="padding-main">
            <view class="bg-white border-radius-main padding-main spacing-mb">
                <view class="tc spacing-mb">
                    <view class="cr-base text-size-lg fw-b">当前团购进度</view>
                    <view class="cr-red text-size-xl fw-b margin-top-sm">{{ groupProgress.current }}/{{ groupProgress.target }}</view>
                    <view class="cr-grey text-size-sm margin-top-xs">还差{{ groupProgress.target - groupProgress.current }}人成团</view>
                </view>
                <view class="progress-bar bg-grey-f5 border-radius-main oh">
                    <view class="progress-fill bg-main" :style="'width:' + (groupProgress.current / groupProgress.target * 100) + '%'"></view>
                </view>
            </view>

            <view class="bg-white border-radius-main padding-main">
                <view class="spacing-nav-title flex-row align-c jc-sb">
                    <text class="text-wrapper title-left-border">团购人员列表</text>
                    <text class="cr-grey text-size-xs">共{{ memberList.length }}人</text>
                </view>
                <view class="member-list">
                    <block v-for="(item, index) in memberList" :key="index">
                        <view :class="'member-item flex-row align-c padding-vertical-main ' + (index < memberList.length - 1 ? 'br-b-e' : '')">
                            <view class="pr">
                                <image class="avatar circle" :src="item.avatar" mode="aspectFill"></image>
                                <view v-if="item.is_leader" class="leader-badge pa">团长</view>
                            </view>
                            <view class="flex-1 flex-width margin-left-main">
                                <view class="flex-row align-c">
                                    <text class="cr-base fw-b single-text">{{ item.nickname }}</text>
                                    <view v-if="item.status == 1" class="status-tag success margin-left-sm">已支付</view>
                                    <view v-else class="status-tag pending margin-left-sm">待支付</view>
                                </view>
                                <view class="cr-grey text-size-xs margin-top-xs">{{ item.join_time }}</view>
                            </view>
                            <view class="tr">
                                <view class="cr-main fw-b">{{ item.quantity }}件</view>
                                <view class="cr-grey text-size-xs">{{ item.amount }}元</view>
                            </view>
                        </view>
                    </block>
                </view>
            </view>
        </view>

        <view class="bottom-fixed bg-white padding-main flex-row">
            <button type="default" class="bg-main cr-white round text-size flex-1" @tap="invite_event">邀请好友</button>
            <button type="default" class="bg-green cr-white round text-size flex-1 margin-left" @tap="share_event">分享团购</button>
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
                groupProgress: {
                    current: 5,
                    target: 10
                },
                memberList: [
                    { id: 1, nickname: '小明', avatar: '/static/images/common/user.png', join_time: '2026-03-13 10:30', is_leader: true, status: 1, quantity: 2, amount: '198.00' },
                    { id: 2, nickname: '小红', avatar: '/static/images/common/user.png', join_time: '2026-03-13 11:20', is_leader: false, status: 1, quantity: 1, amount: '99.00' },
                    { id: 3, nickname: '小刚', avatar: '/static/images/common/user.png', join_time: '2026-03-13 12:15', is_leader: false, status: 1, quantity: 3, amount: '297.00' },
                    { id: 4, nickname: '小美', avatar: '/static/images/common/user.png', join_time: '2026-03-13 14:00', is_leader: false, status: 0, quantity: 1, amount: '99.00' },
                    { id: 5, nickname: '小李', avatar: '/static/images/common/user.png', join_time: '2026-03-13 15:30', is_leader: false, status: 1, quantity: 2, amount: '198.00' },
                    { id: 6, nickname: '小王', avatar: '/static/images/common/user.png', join_time: '2026-03-13 16:00', is_leader: false, status: 1, quantity: 1, amount: '99.00' },
                    { id: 7, nickname: '小张', avatar: '/static/images/common/user.png', join_time: '2026-03-13 16:30', is_leader: false, status: 1, quantity: 2, amount: '198.00' },
                    { id: 8, nickname: '小陈', avatar: '/static/images/common/user.png', join_time: '2026-03-13 17:00', is_leader: false, status: 0, quantity: 1, amount: '99.00' }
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
            invite_event() {
                uni.showToast({
                    title: '邀请链接已复制',
                    icon: 'success'
                });
            },
            share_event() {
                uni.showToast({
                    title: '分享功能开发中',
                    icon: 'none'
                });
            }
        }
    };
</script>

<style>
    .progress-bar {
        height: 16rpx;
    }
    .progress-fill {
        height: 100%;
        transition: width 0.3s ease;
    }
    .member-list .avatar {
        width: 100rpx;
        height: 100rpx;
    }
    .leader-badge {
        bottom: -10rpx;
        left: 0;
        right: 0;
        text-align: center;
        font-size: 20rpx;
        color: #fff;
        background: linear-gradient(135deg, #ff6b6b, #ff8e53);
        border-radius: 10rpx;
        padding: 2rpx 10rpx;
    }
    .status-tag {
        font-size: 20rpx;
        padding: 4rpx 12rpx;
        border-radius: 4rpx;
    }
    .status-tag.success {
        background: #e8f5e9;
        color: #4caf50;
    }
    .status-tag.pending {
        background: #fff3e0;
        color: #ff9800;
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
