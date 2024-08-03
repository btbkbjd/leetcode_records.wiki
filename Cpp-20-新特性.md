# 1. Ranges库
[https://developer.aliyun.com/article/1469342](https://developer.aliyun.com/article/1469342)
```cpp
std::ranges::sort(numbers); // 正序
std::ranges::sort(numbers, std::greater<>()); // 逆序
std::ranges::sort(numbers, [](int a, int b) {return a % 3 < b % 3;}); // 自定义排序
```