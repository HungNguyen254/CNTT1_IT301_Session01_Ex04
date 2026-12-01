Phân tích lỗi
dòng thứ 4 trong hàm top_prices làm thay đổi thứ tự niêm yết giá
bộ nhớ phụ của hàm top_prices sau khi sửa là O(n)
nếu viết - `ranked = prices.sort(reverse=True)` rồi `return ranked[:k]` thì khi return hệ thống sẽ trả về None vì sort sẽ sắp xếp trong mảng gốc và không trả về gì cả 
dòng copy = prices[:] sẽ tạo thêm 100.000 sản phẩm cho bộ nhớ.Hàm không cần bản sao này.bộ nhớ phụ trc khi thêm bản sao sẽ là 100.000 sau khi tạo bản sao có thể lên 200.000
vì ở dòng 34 print average_price([]) đang truyền một mảng rỗng vào đó mà ở trong hàm thì lại không có nghiệp vụ kiểm tra mảng rỗng sẽ trả về cái gì hay khong nên khi gọi hệ thôống sẽ báo lỗi zero division
discount và price trong dòng discounted = prices không phải là 2 list khác nhau, lệnh discounted[i] = discounted[i] * (100-percent) //100 làm giá niêm yết bị giảm 
Tên hàm	                Thời gian (Big-O)	Bộ nhớ phụ (Big-O)
top_prices	            O(n log n)	           O(n)
average_price	        O(n)	               O(1)
cheapest_after_discount	O(n)	               O(1)
