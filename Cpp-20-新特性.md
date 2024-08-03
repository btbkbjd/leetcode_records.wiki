# 1. Ranges库
[https://developer.aliyun.com/article/1469342](https://developer.aliyun.com/article/1469342)
```cpp
std::ranges::sort(numbers); // 正序
std::ranges::sort(numbers, std::greater<>()); // 逆序
std::ranges::sort(numbers, [](int a, int b) {return a % 3 < b % 3;}); // 自定义排序
std::ranges::sort(people, {}, &Person::age); // 第三个参数：投影，用投影代替lambda表达式。
```

```cpp
ranges::nth_element(cards, cards.end() - cnt); // 使得某个元素位于其最终排序位置上，左侧的元素不大于它，右侧的元素不小于它。
```