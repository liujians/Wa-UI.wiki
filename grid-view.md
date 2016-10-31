grid-view是为了更支持wx:for

使得布局容器每行固定列数并自动换行

![](https://github.com/liujians/Wa-UI/blob/master/image/show/grid-view.png)

    
    <view class="wa-grid text-center">
      <view wx:for="{{list}}" wx:for-item="i" class="wa-grid-33 border-basic">three</view>
      <view wx:for="{{list2}}" wx:for-item="i" class="wa-grid-50 border-basic">50</view>
    </view>