<template>
    <view :class="theme_view">
        <view class="group-page">
            <view class="padding-horizontal-main padding-top-main">
                <view class="group-header bg-white border-radius-main padding-main spacing-mb">
                    <view class="header-title fw-b text-size-lg cr-black tc spacing-mb">团购人员列表</view>
                    <view class="header-info flex-row jc-sa tc">
                        <view class="info-item">
                            <view class="info-value cr-red fw-b text-size-xl">{{ groupInfo.totalCount }}</view>
                            <view class="info-label cr-grey text-size-sm">参团人数</view>
                        </view>
                        <view class="divider-v"></view>
                        <view class="info-item">
                            <view class="info-value cr-main fw-b text-size-xl">{{ groupInfo.targetCount }}</view>
                            <view class="info-label cr-grey text-size-sm">目标人数</view>
                        </view>
                        <view class="divider-v"></view>
                        <view class="info-item">
                            <view class="info-value cr-green fw-b text-size-xl">{{ groupInfo.remainingCount }}</view>
                            <view class="info-label cr-grey text-size-sm">剩余名额</view>
                        </view>
                    </view>
                </view>

                <view class="member-list bg-white border-radius-main">
                    <view class="list-title padding-main fw-b text-size-md cr-black">参团成员</view>
                    <view class="member-item flex-row align-c padding-main" v-for="(item, index) in memberList" :key="index">
                        <image class="member-avatar border-radius-circle" :src="item.avatar" mode="aspectFill"></image>
                        <view class="member-info flex-1 margin-left-main">
                            <view class="member-name cr-black text-size-sm">{{ item.name }}</view>
                            <view class="member-time cr-grey text-size-xs margin-top-xs">{{ item.joinTime }}</view>
                        </view>
                        <view class="member-status">
                            <text v-if="item.isLeader" class="leader-tag bg-main cr-white text-size-xs round padding-horizontal-sm padding-vertical-xs">团长</text>
                            <text v-else class="member-tag bg-grey-f5 cr-grey text-size-xs round padding-horizontal-sm padding-vertical-xs">团员</text>
                        </view>
                    </view>
                </view>

                <view class="tips-content padding-main spacing-mt">
                    <view class="tips-title cr-grey text-size-sm spacing-mb-sm">温馨提示</view>
                    <view class="tips-item cr-grey text-size-xs spacing-mb-xs" v-for="(tip, index) in tips" :key="index">
                        <text class="tips-dot">•</text> {{ tip }}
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

export default {
    data() {
        return {
            theme_view: app.globalData.get_theme_value_view(),
            groupInfo: {
                totalCount: 156,
                targetCount: 200,
                remainingCount: 44
            },
            memberList: [
                { id: 1, name: '张**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 10:30:25', isLeader: true },
                { id: 2, name: '李**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 10:35:18', isLeader: false },
                { id: 3, name: '王**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 10:42:33', isLeader: false },
                { id: 4, name: '赵**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 11:05:47', isLeader: false },
                { id: 5, name: '刘**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 11:20:12', isLeader: false },
                { id: 6, name: '陈**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 11:35:28', isLeader: false },
                { id: 7, name: '杨**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 12:10:55', isLeader: false },
                { id: 8, name: '黄**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 12:45:33', isLeader: false },
                { id: 9, name: '周**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 13:20:18', isLeader: false },
                { id: 10, name: '吴**', avatar: '/static/images/common/user.png', joinTime: '2024-01-15 14:05:42', isLeader: false }
            ],
            tips: [
                '团购活动结束后，系统将自动统计参团人数',
                '达到目标人数即视为团购成功，商品将在7天内发货',
                '未达到目标人数，系统将自动原路退款',
                '如有疑问，请联系客服咨询'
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
        if ((this.$refs.common || null) != null) {
            this.$refs.common.on_show();
        }
    }
};
</script>

<style scoped>
.group-page {
    min-height: 100vh;
    background-color: #f5f5f5;
}

.group-header {
    background: linear-gradient(135deg, #fff5f5 0%, #fff 100%);
}

.divider-v {
    width: 1rpx;
    height: 60rpx;
    background-color: #eee;
}

.member-avatar {
    width: 80rpx;
    height: 80rpx;
}

.member-item:not(:last-child) {
    border-bottom: 1rpx solid #f5f5f5;
}

.leader-tag {
    background-color: #e22c08;
}

.member-tag {
    background-color: #f5f5f5;
}

.tips-content {
    background-color: #fff;
    border-radius: 20rpx;
}

.tips-dot {
    margin-right: 10rpx;
}
</style>
