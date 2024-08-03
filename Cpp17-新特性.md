# 1. std::reduce,可并行的归约操作，支持求和、求积、求最值、连接字符串等。头文件：numeric
[https://zh.cppreference.com/w/cpp/algorithm/reduce](https://zh.cppreference.com/w/cpp/algorithm/reduce)
```cpp
int sum = std::reduce(numbers.begin(), numbers.end(), 0); // 求和
int product = std::reduce(numbers.begin(), numbers.end(), 1, std::multiplies<int>()); // 求积
int max_value = std::reduce(numbers.begin(), numbers.end(), INT_MIN, [](int a, int b) { return std::max(a, b); }); //求最值
std::vector<std::string> words = {"Hello", "world"};
std::string sentence = std::reduce(words.begin(), words.end(), std::string(), [](const std::string& a, const std::string& b) { return a + " " + b; });// 连接字符串
```