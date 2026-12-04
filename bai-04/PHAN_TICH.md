# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ
do prices.sort(reverse=True) nên giá thứ tự bị đổi

  ranked = sorted(prices, reverse=True)
  return ranked[:k]

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)
sẽ báo lỗi vì sort sắp xếp bản chính và trả về None nên khi dùng [:k] để cắt ranked thì sẽ bị lỗi
## 3. Bản sao trong average_price
- tạo thêm 100000 sản phẩm 
- không cần bản sao
- bộ nhớ phụ là O(n) trước sửa. O(1) sau 
## 4. ZeroDivisionError và cách sửa
    if len(prices) == 0:
      return None
    total = 0
    for p in prices:
        total += p
    return total / len(prices)
## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết
- cả 2 đều cùng là 1 list cũ 

discounted[i] = discounted[i] * (100 - percent) // 100

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)
def cheapest_after_discount(prices, percent):
  if len(prices) == 0:
    return None
  min_price=prices[0]*(100-percent)//100
  for i in range(1, len(prices)):
    after = prices[i]*(100-percent)//100
    if after<min_price:
      min_price =after
  return min_price
## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `top_prices` |O(n logn)     |O(n) |
| `average_price` |O(n) |O(1) |
| `cheapest_after_discount` |O(n) |O(1) |
