# Đáp án ôn tập Nhập môn Trí tuệ nhân tạo

Tài liệu gồm 200 câu trắc nghiệm và 100 bài trả lời ngắn. Số câu và số trang theo thứ tự trong PDF. Chữ cái ở Phần I là phương án gốc trong PDF. Khi web bật xáo trộn, hãy đối chiếu số câu trong đề và nội dung đáp án.

## Phần I · Trắc nghiệm

### Tìm kiếm không có heuristic (1–24)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 1 | 1 | **B. Độ sâu của lời giải nông nhất** | Trong phân tích tìm kiếm, d là độ sâu của lời giải nông nhất tính từ nút gốc. |
| 2 | 1 | **D. C** | Stack lấy phần tử thêm sau cùng trước. C nằm ở đỉnh nên được lấy trước. |
| 3 | 1 | **A. Goal test** | Goal test kiểm tra trạng thái hiện tại đã thỏa điều kiện đích, ở đây là phòng có máy chiếu. |
| 4 | 1 | **C. S–K–M–G** | Lần ngược các nút cha được G → M → K → S. Đảo thứ tự được S → K → M → G. |
| 5 | 1 | **A. Q** | UCS lấy nút có chi phí tích lũy g nhỏ nhất. Q có g = 2. |
| 6 | 1 | **A. Có tìm được lời giải khi lời giải tồn tại, với các điều kiện đã xét?** | Completeness xét khả năng tìm ra lời giải khi có lời giải, dưới các giả thiết áp dụng. |
| 7 | 1 | **C. Có thể còn đường chi phí thấp hơn chưa được xét** | Khi mới sinh đích, frontier vẫn có thể chứa một đường dẫn tới đích với tổng chi phí thấp hơn. |
| 8 | 1 | **D. Cập nhật chi phí tốt hơn thành 7** | Đường mới giảm g từ 12 xuống 7, nên cần cập nhật chi phí và nút cha theo đường mới. |
| 9 | 2 | **A. Ngăn xếp lời gọi hàm đệ quy** | Các lời gọi đệ quy tạo ngăn xếp LIFO, cho phép DFS đi sâu rồi quay lui. |
| 10 | 2 | **A. Initial state** | K là vị trí của robot trước khi thực hiện hành động đầu tiên, tức trạng thái ban đầu. |
| 11 | 2 | **C. K** | N được thêm ở cuối queue. FIFO vẫn lấy K ở đầu queue trước. |
| 12 | 2 | **A. 3** | S → U → V → G có 3 cạnh, còn nhánh S → W → X → Y → G có 4 cạnh. |
| 13 | 2 | **A. 6** | Các đường qua X, qua Y và đi thẳng có chi phí lần lượt 6, 9 và 10. UCS trả về 6. |
| 14 | 2 | **D. Frontier** | Frontier chứa các nút đã được sinh và còn chờ mở rộng. |
| 15 | 2 | **C. Phải lưu nhiều node ở các mức đang chờ xử lý** | BFS mở rộng lần lượt theo độ sâu. Số nút cùng chờ xử lý ở một mức có thể tăng nhanh theo độ phân nhánh. |
| 16 | 2 | **D. 11** | Chi phí đường đi bằng tổng chi phí các hành động: 4 + 6 + 1 = 11. |
| 17 | 3 | **B. 4** | Branching factor tối đa là số nút con lớn nhất của một nút, bằng 4. |
| 18 | 3 | **A. State thu được sau khi thực hiện a** | Mô hình chuyển trạng thái xác định trạng thái kế tiếp khi áp dụng hành động a tại S. Trong mô hình ngẫu nhiên, nó có thể cho phân phối trạng thái kế tiếp. |
| 19 | 3 | **D. State space** | State space là tập tất cả trạng thái hợp lệ của bài toán. |
| 20 | 3 | **A. State đó xuất hiện ở hai node khác nhau** | Nút của cây tìm kiếm biểu diễn một đường đi cụ thể. Hai đường khác nhau có thể kết thúc ở cùng trạng thái. |
| 21 | 3 | **C. Thay đổi thứ tự xét các nhánh** | DFS đi sâu theo nhánh được xét trước, nên đổi thứ tự xét nhánh có thể đổi lời giải tìm thấy đầu tiên. |
| 22 | 3 | **C. Không đưa vào danh sách action hợp lệ tại vị trí đó** | Danh sách hành động hợp lệ phụ thuộc vào trạng thái. Đi thang máy không khả dụng tại vị trí này. |
| 23 | 3 | **A. Robot hiện ở phòng R2** | Vị trí hiện tại ở R2 mô tả một cấu hình của robot trong bài toán. |
| 24 | 3 | **C. Việc xử lý lặp lại trạng thái đã gặp** | Visited giúp nhận ra trạng thái đã gặp, tránh mở rộng lặp qua các chu trình. |

### Tìm kiếm heuristic và đối kháng (25–48)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 25 | 4 | **D. Chi phí tính heuristic có thể làm giảm lợi ích của việc giảm số node mở rộng** | Đánh giá heuristic tốn thời gian ở mỗi nút. Phần chi phí đó có thể triệt tiêu thời gian tiết kiệm nhờ mở rộng ít nút. |
| 26 | 4 | **B. Không, vì 8 lớn hơn 7** | Điều kiện yêu cầu 8 ≤ 3 + 4 = 7. Bất đẳng thức sai nên heuristic thiếu nhất quán trên cạnh này. |
| 27 | 4 | **C. Greedy không đảm bảo tối ưu chi phí** | Greedy Best-First ưu tiên h nhỏ và bỏ qua g. Đường có vẻ gần đích vẫn có thể đắt. |
| 28 | 4 | **D. 13** | A\* dùng f(n) = g(n) + h(n) = 8 + 5 = 13. |
| 29 | 4 | **D. Giảm utility nhìn từ phía MAX** | MIN chọn nước đi làm utility của MAX nhỏ nhất theo mô hình đối kháng. |
| 30 | 4 | **A. Y** | Greedy ưu tiên h nhỏ nhất trong frontier. Y có h = 3, nhỏ hơn 5 và 8. |
| 31 | 4 | **C. Admissibility** | Cộng các bất đẳng thức nhất quán dọc đường tối ưu và dùng h(goal) = 0 cho h(n) ≤ chi phí tối ưu còn lại. |
| 32 | 4 | **D. Informed search sử dụng thông tin ước lượng hướng tới mục tiêu** | Informed search dùng heuristic ước lượng triển vọng đi tới đích để chọn nút. |
| 33 | 5 | **D. Giá trị tốt nhất (nhỏ nhất) MIN đã có thể bảo đảm ở phần xét** | β là cận trên do lựa chọn tốt nhất mà MIN đã tìm được trong phần đang xét. |
| 34 | 5 | **C. Giới hạn độ sâu và đánh giá trạng thái tại điểm dừng** | Có thể dừng ở một độ sâu cố định và dùng hàm đánh giá cho trạng thái tại điểm cắt. |
| 35 | 5 | **D. Từ trạng thái xuất phát đến n theo đường đang xét** | g(n) là tổng chi phí các cạnh đã đi từ trạng thái xuất phát đến n trên đường đang xét. |
| 36 | 5 | **B. A\* còn xét chi phí đã đi g** | Greedy chỉ so h. A\* so g + h nên phân biệt được hai nút có cùng h nhưng khác g. |
| 37 | 5 | **A. Một nước đi làm thay đổi trạng thái trò chơi** | Cạnh nối trạng thái trước và sau một nước đi hợp lệ. |
| 38 | 5 | **C. h(n) không lớn hơn chi phí tối ưu thực tế còn lại** | Admissibility yêu cầu h(n) không vượt chi phí tối ưu thực tế từ n đến đích. |
| 39 | 5 | **C. Giá trị đánh giá kết quả trò chơi theo quy ước** | Utility ở trạng thái kết thúc là giá trị kết quả, chẳng hạn thắng, hòa hoặc thua, theo góc nhìn quy định. |
| 40 | 5 | **C. Số node cần xem xét** | Alpha–Beta bỏ qua những nhánh không thể ảnh hưởng tới giá trị Minimax, nên có thể xét ít nút hơn. |
| 41 | 5 | **D. Giá trị tốt nhất MAX đã có thể bảo đảm ở phần xét** | α là cận dưới theo lựa chọn tốt nhất mà MAX đã tìm được trong phần đang xét. |
| 42 | 6 | **D. Ước lượng phần chi phí chưa đi từ u đến đích** | h(u) ước lượng chi phí từ u tới đích. Phần chi phí đã đi thuộc g(u). |
| 43 | 6 | **C. 6** | Hai nút MIN trả về min(8, 4) = 4 và min(6, 9) = 6. Gốc MAX chọn 6. |
| 44 | 6 | **D. Kết quả phụ thuộc cả lựa chọn của đối thủ** | Trạng thái tiếp theo và kết quả còn phụ thuộc vào những nước đi mà đối thủ chọn. |
| 45 | 6 | **A. Khoảng cách đường chim bay tới đích** | Đường chim bay ước lượng khoảng cách còn lại và không dài hơn đường bộ giữa cùng hai điểm. |
| 46 | 6 | **C. Cắt những nhánh còn lại không ảnh hưởng quyết định** | Khi α ≥ β, phần còn lại của nhánh đang xét không thể cải thiện lựa chọn của tổ tiên, nên có thể cắt. |
| 47 | 6 | **A. Số node được cắt tỉa** | Thứ tự tốt có thể siết α và β sớm, cắt được nhiều nút hơn. Giá trị Minimax ở gốc vẫn giữ nguyên. |
| 48 | 6 | **C. A đáng được ưu tiên nhưng chưa chắc thuộc lời giải tối ưu** | Heuristic chỉ ước lượng độ triển vọng. Cần xét thêm chi phí thực và các đường khác để kết luận tối ưu. |

### Tối ưu và CSP (49–71)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 49 | 6 | **C. Hướng cải thiện khó đi theo các bước lân cận đơn giản.** | Ridge là dạng địa hình mà hướng tăng tốt khó đi theo các bước lân cận hiện có, nên leo đồi dễ tiến chậm hoặc mắc kẹt. |
| 50 | 7 | **C. {xanh,vàng}** | X đã là đỏ nên loại đỏ khỏi domain Y theo X ≠ Y. Hai giá trị còn lại là xanh và vàng. |
| 51 | 7 | **D. Plateau** | Plateau là một vùng phẳng của hàm đánh giá, nơi nhiều trạng thái lân cận có cùng điểm. |
| 52 | 7 | **C. Không, vì vi phạm ràng buộc đã biết** | X và Y cùng bằng 2 nên phép gán vi phạm trực tiếp X ≠ Y. |
| 53 | 7 | **B. Không thể xem là phương án hợp lệ nếu ràng buộc bắt buộc bị vi phạm** | Một lời giải khả thi phải thỏa mọi ràng buộc bắt buộc. Điểm mục tiêu cao không bù được vi phạm. |
| 54 | 7 | **C. Gán giá trị đánh giá chất lượng phương án.** | Hàm mục tiêu gán một giá trị cho mỗi phương án để so sánh và tìm cực tiểu hoặc cực đại. |
| 55 | 7 | **D. Một lời giải hiện tại thông qua các thay đổi cục bộ** | Local Search đi từ lời giải hiện tại tới các lời giải lân cận bằng những thay đổi cục bộ. |
| 56 | 7 | **C. Tất cả biến đều được gán giá trị** | Complete assignment là phép gán đã có giá trị cho tất cả biến. Tính đầy đủ và tính thỏa ràng buộc là hai điều kiện riêng. |
| 57 | 7 | **B. Di chuyển giữa các phương án có cùng điểm để thoát vùng phẳng** | Bước đi ngang giữ nguyên điểm và có thể đưa thuật toán tới vị trí có hàng xóm tốt hơn ở ngoài vùng phẳng. |
| 58 | 7 | **D. Khởi động lại từ các lời giải ban đầu khác nhau** | Khởi động từ các điểm ban đầu khác nhau giúp tìm kiếm ở những vùng khác nhau của không gian lời giải. |
| 59 | 8 | **C. Không, cần ít nhất ba màu** | Ba vùng tạo thành tam giác. Mỗi cặp cần khác màu nên phải có ít nhất ba màu. |
| 60 | 8 | **C. Loại bỏ nhánh gán đang vi phạm ràng buộc trước khi gán hết biến** | Ràng buộc đã vi phạm ở một phép gán bộ phận thì các phép gán mở rộng nó cũng vi phạm. Có thể bỏ cả nhánh. |
| 61 | 8 | **A. Lịch chỉ đổi ca của một môn** | Hai lịch là lân cận khi có thể chuyển từ lịch này sang lịch kia bằng đúng một phép đổi ca cho một môn. |
| 62 | 8 | **C. Hai vùng có ràng buộc về màu** | Cạnh trong đồ thị ràng buộc biểu diễn quan hệ giữa hai biến, ở đây là yêu cầu hai vùng kề khác màu. |
| 63 | 8 | **A. B** | MRV chọn biến có ít giá trị hợp lệ còn lại nhất. B chỉ còn 1 giá trị. |
| 64 | 8 | **D. Giá trị làm mất 1 lựa chọn** | LCV ưu tiên giữ nhiều lựa chọn cho các biến chưa gán. Mất 1 lựa chọn tốt hơn mất 4. |
| 65 | 8 | **D. Partial assignment** | X và Y đã có giá trị, nhưng Z chưa được gán, nên đây là phép gán bộ phận. |
| 66 | 8 | **D. Local optimum** | Điểm 72 cao hơn mọi hàng xóm nhưng thấp hơn phương án 85 ở xa, nên là cực đại cục bộ. |
| 67 | 9 | **D. Quay về biến trước để thử lựa chọn khác** | Khi biến hiện tại hết giá trị hợp lệ, quay lui và thử giá trị khác cho biến đã gán trước đó. |
| 68 | 9 | **C. Có, thỏa cả hai ràng buộc** | Đỏ khác xanh ở cả hai cặp A–B và B–C. Đề không đặt ràng buộc A ≠ C. |
| 69 | 9 | **B. Lời giải ứng viên** | Lịch cụ thể đang được xét là một lời giải ứng viên để kiểm tra ràng buộc và tính điểm. |
| 70 | 9 | **D. Q** | Từ P đi lên Q vì 7 > 1. Hai hàng xóm của Q là P = 1 và R = 3, đều thấp hơn 7. |
| 71 | 9 | **A. Các biến, miền giá trị tương ứng và các ràng buộc** | CSP xác định tập biến, miền giá trị của từng biến và các ràng buộc trên các phép gán. |

### Biểu diễn tri thức và logic (72–95)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 72 | 9 | **D. Rút ra kết luận từ tri thức đã biết theo quy tắc** | Inference là suy luận ra thông tin mới bằng các quy tắc áp dụng lên dữ kiện hoặc tri thức có sẵn. |
| 73 | 9 | **C. Sai** | Trong logic mệnh đề, kéo theo chỉ sai khi tiền đề đúng và hậu quả sai. |
| 74 | 9 | **B. 7 là số lẻ.** | «7 là số lẻ» là câu khẳng định có giá trị đúng. Các phương án còn lại là câu hỏi hoặc mệnh lệnh. |
| 75 | 9 | **B. Có ngữ cảnh và ý nghĩa cụ thể** | Phát biểu gắn số 40 với ngữ cảnh sức chứa và đối tượng cụ thể là phòng A. |
| 76 | 10 | **D. 8** | Mỗi mệnh đề nguyên tử nhận hai giá trị chân trị, nên có 2³ = 8 tổ hợp. |
| 77 | 10 | **D. Fact** | Đây là một khẳng định cụ thể được đưa vào cơ sở tri thức dưới dạng sự kiện. |
| 78 | 10 | **A. học** | Bộ ba có dạng (chủ thể, quan hệ, đối tượng). Quan hệ nằm ở giữa, là «học». |
| 79 | 10 | **A. Backward chaining** | Backward chaining lấy kết luận làm đích rồi truy ngược qua các luật để kiểm tra tiền đề. |
| 80 | 10 | **D. Đúng** | Phủ định đổi giá trị chân trị. P sai thì ¬P đúng. |
| 81 | 10 | **B. Forward chaining** | Forward chaining là suy luận tiến, bắt đầu từ dữ kiện rồi áp dụng luật để sinh kết luận mới. |
| 82 | 10 | **C. Quan hệ giữa hai đối tượng** | Vị từ prerequisite(X,Y) biểu diễn một quan hệ tiên quyết giữa hai đối tượng X và Y. |
| 83 | 10 | **C. Đúng** | Phép tuyển P ∨ Q đúng nếu ít nhất một vế đúng. Q đã đúng nên kết quả đúng. |
| 84 | 11 | **C. Không, phủ định tiền đề không đủ căn cứ** | Khi P sai, P → Q đúng dù Q đúng hay sai. Vì vậy chưa suy được ¬Q. |
| 85 | 11 | **A. C đúng** | Từ A và A → B suy B đúng. Kết hợp B với B → C suy C đúng. |
| 86 | 11 | **D. Kích hoạt kết luận khi tiền đề đúng** | Luật IF–THEN cho phép suy ra hậu quả khi điều kiện ở vế IF được thỏa. |
| 87 | 11 | **C. ∃** | ∃ là lượng từ tồn tại, dùng để khẳng định có ít nhất một đối tượng thỏa tính chất. |
| 88 | 11 | **B. P và Q có cùng giá trị chân trị** | P ↔ Q tương đương cả hai chiều kéo theo, đúng khi P và Q cùng đúng hoặc cùng sai. |
| 89 | 11 | **C. Với mọi x** | ∀ là lượng từ phổ quát. ∀x đọc là «với mọi x». |
| 90 | 11 | **B. Đổi Y thành đúng và giữ nguyên X** | Phép hội đúng khi cả hai vế cùng đúng. X đã đúng nên chỉ cần đổi Y thành đúng. |
| 91 | 11 | **A. Đúng** | P ∨ Q sai vì cả P lẫn Q đều sai. Phủ định của biểu thức đó là đúng. |
| 92 | 11 | **A. ¬P** | Nếu P đúng thì Q phải đúng, mâu thuẫn với ¬Q. Theo Modus Tollens, suy ra ¬P. |
| 93 | 12 | **A. Không, đây có thể là lỗi khẳng định hậu quả** | Q đúng vẫn có thể đi cùng P sai và P → Q đúng. Suy P từ Q là lỗi khẳng định hậu quả. |
| 94 | 12 | **B. Mệnh đề phức** | Biểu thức kết hợp các mệnh đề nguyên tử bằng phủ định và tuyển, nên là mệnh đề phức. |
| 95 | 12 | **C. Truy vấn và suy luận từ tri thức đã lưu.** | Cơ sở tri thức lưu sự kiện và quy tắc để hệ thống có thể truy vấn và suy ra thông tin. |

### Bất định và xác suất (96–117)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 96 | 12 | **B. Tỷ lệ mắc bệnh trong quần thể trước khi biết kết quả xét nghiệm** | Base rate là xác suất mắc bệnh ban đầu, trước khi điều kiện hóa theo kết quả xét nghiệm. |
| 97 | 12 | **C. 1,2** | Xác suất phải thuộc \[0, 1\]. Giá trị 1,2 vượt cận trên. |
| 98 | 12 | **C. Likelihood** | P(E∣H) đo xác suất thấy bằng chứng E khi giả sử H đúng, tức likelihood của H đối với E. |
| 99 | 12 | **D. Posterior** | Posterior P(H∣E) là xác suất giả thuyết sau khi cập nhật bằng chứng E. |
| 100 | 12 | **C. 0,30** | Theo Bayes, P(H∣E) = P(E∣H) × P(H) / P(E) = 0,6 × 0,25 / 0,5 = 0,30. |
| 101 | 12 | **D. Prior** | P(H) trước khi quan sát bằng chứng mới là prior, tức xác suất tiên nghiệm. |
| 102 | 13 | **B. 0,40** | B và ¬B chia biến cố A thành hai phần rời nhau. P(A) = 0,15 + 0,25 = 0,40. |
| 103 | 13 | **B. Evidence dùng để cập nhật niềm tin** | Quan sát từ camera là bằng chứng E giúp cập nhật xác suất của giả thuyết. |
| 104 | 13 | **B. Sự kiện có khả năng cao nhưng vẫn có thể không xảy ra** | Xác suất 0,95 là cao nhưng chưa bằng 1. Sự kiện vẫn có xác suất 0,05 không xảy ra. |
| 105 | 13 | **A. Một biến ngẫu nhiên** | Mỗi nút trong Bayesian Network tương ứng một biến ngẫu nhiên có phân phối phụ thuộc vào các nút cha theo mô hình. |
| 106 | 13 | **C. 0,3** | X chỉ có hai giá trị nên P(X=sai∣Y) = 1 − 0,7 = 0,3. |
| 107 | 13 | **D. 0,24** | Theo xác suất toàn phần, P(E) = 0,8 × 0,2 + 0,1 × 0,8 = 0,24. |
| 108 | 13 | **D. 0,40** | P(X∣Y) = P(X ∩ Y) / P(Y) = 0,18 / 0,45 = 0,40. |
| 109 | 13 | **C. Mức độ tin tưởng của hệ thống vào một giả thuyết** | Belief lượng hóa mức tin tưởng vào một giả thuyết hoặc trạng thái, thường bằng xác suất. |
| 110 | 14 | **C. Mạng mô hình hóa sự phụ thuộc xác suất; không tự động chứng minh quan hệ nhân quả** | Cạnh chỉ ra Y có X làm nút cha trong phân phối của mô hình. Muốn diễn giải nhân quả cần thêm giả thiết. |
| 111 | 14 | **B. 0,92** | Không lỗi là biến cố bù của lỗi, nên xác suất là 1 − 0,08 = 0,92. |
| 112 | 14 | **B. 0,10** | Vì hai biến cố độc lập, P(A ∩ B) = 0,5 × 0,2 = 0,10. |
| 113 | 14 | **C. Không, vì 0,3 khác 0,4 × 0,5** | Độc lập đòi hỏi P(A ∩ B) = P(A)P(B) = 0,20, khác 0,30 theo đề. |
| 114 | 14 | **C. Y, để tính xác suất của X** | Biến cố sau dấu điều kiện là Y. Ta tính xác suất X khi biết Y đã xảy ra. |
| 115 | 14 | **D. Xác suất cả A và B cùng xảy ra** | Giao A ∩ B gồm đúng các kết quả thuộc cả hai biến cố A và B. |
| 116 | 14 | **D. Thông tin quan sát không hoàn hảo** | Dữ liệu cảm biến có nhiễu nên quan sát không phản ánh chính xác hoàn toàn trạng thái thực. |
| 117 | 14 | **A. 0,3** | Hai kết quả loại trừ nhau và bao quát mọi khả năng, nên p = 1 − 0,7 = 0,3. |

### MDP và học tăng cường (118–138)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 118 | 14 | **D. Reinforcement Learning** | Tác tử học chiến lược qua tương tác, thử hành động và dùng phần thưởng làm tín hiệu học. |
| 119 | 15 | **C. Return kỳ vọng khi bắt đầu từ state đó và tuân theo policy** | Giá trị V theo một policy là kỳ vọng tổng phần thưởng tương lai, tính theo quy ước chiết khấu, khi xuất phát từ trạng thái đó. |
| 120 | 15 | **A. Hành động đó có thể dẫn đến phần thưởng tương lai thấp** | Hành động có thưởng tức thời cao có thể đưa tác tử đến trạng thái với tổng phần thưởng tương lai thấp. |
| 121 | 15 | **A. Toàn bộ lịch sử trước state hiện tại** | Tính Markov cho phép xác định phân phối bước kế tiếp từ trạng thái và hành động hiện tại mà không cần thêm lịch sử. |
| 122 | 15 | **A. Exploitation** | Exploitation là tận dụng ước lượng hiện có để chọn hành động được đánh giá tốt nhất. |
| 123 | 15 | **D. Được coi trọng hơn so với hiện tại** | Ở bước tương lai cách k bước với k ≥ 1, trọng số γᵏ tăng khi γ tăng từ 0,2 lên 0,9. |
| 124 | 15 | **A. 0** | Trạng thái terminal kết thúc episode nên giá trị dùng để ước lượng phần tương lai bằng 0. Reward của bước đi vào terminal vẫn được tính. |
| 125 | 15 | **C. State–action** | Mỗi ô Q(s,a) là ước lượng giá trị khi chọn hành động a tại trạng thái s. |
| 126 | 15 | **A. 6** | Phần thưởng kỳ vọng là trung bình có trọng số xác suất: 0,6 × 10 + 0,4 × 0 = 6. |
| 127 | 16 | **C. 4,5** | Mục tiêu cập nhật là 4 + 0,5 × 6 = 7. Q mới = 2 + 0,5 × (7 − 2) = 4,5. |
| 128 | 16 | **C. MDP mô tả bài toán; cần phương pháp để tìm hoặc đánh giá cách hành động** | MDP mô tả trạng thái, hành động, chuyển tiếp và phần thưởng. Thuật toán giải dùng mô tả đó để đánh giá hoặc tìm policy. |
| 129 | 16 | **B. Episode** | Episode là một chuỗi tương tác bắt đầu ở trạng thái khởi đầu và kết thúc theo điều kiện của nhiệm vụ. |
| 130 | 16 | **B. Reward âm cho kết quả hành động** | −5 là tín hiệu phần thưởng âm mà tác tử nhận khi hành động dẫn tới va chạm. |
| 131 | 16 | **C. Ước lượng chất lượng của một policy đã cho** | Policy evaluation tính hoặc ước lượng hàm giá trị khi tác tử tuân theo một policy cố định. |
| 132 | 16 | **D. Exploration** | Exploration là thử hành động chưa hiểu rõ để thu thập thêm thông tin. |
| 133 | 16 | **C. 8** | Thay vào công thức: G = 6 + 0,25 × 8 = 8. |
| 134 | 16 | **A. Stochastic transition** | Chuyển tiếp là ngẫu nhiên vì cùng một cặp trạng thái và hành động có nhiều trạng thái kế tiếp khả dĩ. |
| 135 | 17 | **A. Markov Decision Process** | MDP mô hình hóa quyết định theo chuỗi cùng chuyển tiếp ngẫu nhiên và phần thưởng ở từng bước. |
| 136 | 17 | **D. 0** | Các phần thưởng sau bước hiện tại nhân với γᵏ, k ≥ 1. Khi γ = 0, các trọng số này bằng 0. |
| 137 | 17 | **D. Policy** | Policy quy định cách chọn hành động theo trạng thái. Một bảng chọn đúng một hành động mỗi trạng thái là policy tất định. |
| 138 | 17 | **C. Vị trí và mức pin hiện tại** | Vị trí và mức pin đều liên quan đến kết quả di chuyển. Ghi cả hai làm mô tả trạng thái đủ thông tin hơn. |

### Học máy cơ bản (139–160)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 139 | 17 | **D. Feature** | Diện tích là đặc trưng đầu vào dùng để dự đoán. Giá nhà là mục tiêu đầu ra. |
| 140 | 17 | **D. Đi theo nhánh tương ứng với kết quả điều kiện** | Tại mỗi nút trong, điều kiện chia dữ liệu quyết định nhánh cần đi tới, cho đến khi gặp lá. |
| 141 | 17 | **A. Overfitting** | Chênh lệch lớn giữa train và test độc lập cùng phân phối là dấu hiệu mô hình đã quá khớp tập train. |
| 142 | 17 | **C. Data leakage** | Điểm cuối kỳ chưa có ở thời điểm cần dự đoán. Dùng nó đưa thông tin tương lai vào đầu vào và gây rò rỉ dữ liệu. |
| 143 | 18 | **B. Machine Learning** | Machine Learning học quy luật từ dữ liệu quá khứ để dự đoán trên dữ liệu mới. |
| 144 | 18 | **B. Clustering** | Clustering là học không giám sát để gom các mẫu tương tự khi chưa có nhãn. |
| 145 | 18 | **D. Một mẫu dữ liệu** | Mỗi hàng thường là một mẫu hoặc quan sát. Các cột biểu diễn thuộc tính hoặc nhãn. |
| 146 | 18 | **C. Tránh feature có thang đo lớn lấn át phép tính khoảng cách** | k-NN dựa trên khoảng cách. Đặc trưng có thang đo lớn có thể chi phối khoảng cách nếu chưa được chuẩn hóa. |
| 147 | 18 | **D. 75%** | Recall = TP / (TP + FN) = 36 / (36 + 12) = 75%. |
| 148 | 18 | **C. Khi dùng mô hình để tạo đầu ra cho dữ liệu đầu vào** | Prediction là áp dụng mô hình để tạo đầu ra cho một đầu vào. |
| 149 | 18 | **D. Regression** | Mức tiêu thụ theo kWh là một đại lượng định lượng, phù hợp với bài toán hồi quy. |
| 150 | 18 | **D. 80%** | Precision = TP / (TP + FP) = 24 / (24 + 6) = 80%. |
| 151 | 19 | **A. Classification** | Mô hình chọn một trong ba nhãn rời rạc, nên đây là phân loại đa lớp. |
| 152 | 19 | **D. 82%** | Accuracy = số dự đoán đúng / tổng số mẫu = 41 / 50 = 82%. |
| 153 | 19 | **C. 5** | K-means đặt tâm tại trung bình các điểm trong cụm: (2 + 4 + 9) / 3 = 5. |
| 154 | 19 | **A. Lựa chọn hoặc điều chỉnh mô hình trong quá trình phát triển** | Validation dùng để so sánh các cấu hình, chọn siêu tham số hoặc quyết định khi nào dừng huấn luyện. |
| 155 | 19 | **A. X** | Trong ba hàng xóm gần nhất, X có 2 phiếu và Y có 1 phiếu, nên chọn X. |
| 156 | 19 | **B. Hoạt động tốt trên dữ liệu mới phù hợp với bài toán** | Generalization là khả năng duy trì chất lượng trên các mẫu mới phù hợp với bài toán. |
| 157 | 19 | **C. Đánh giá mô hình sau huấn luyện trên dữ liệu chưa dùng để học** | Tập test độc lập cho phép đo chất lượng của mô hình đã chọn trên dữ liệu chưa dùng để huấn luyện hay tinh chỉnh. |
| 158 | 19 | **A. Học các tham số hoặc quy luật của mô hình từ dữ liệu** | Training dùng dữ liệu để điều chỉnh tham số hoặc rút ra quy luật của mô hình. |
| 159 | 20 | **B. Label** | Thời gian thực tế là giá trị mục tiêu đã quan sát, tức nhãn của bài toán hồi quy. |
| 160 | 20 | **D. Underfitting** | Mô hình quá đơn giản nên không học được quy luật ngay cả trên tập train, dấu hiệu của underfitting. |

### Mạng nơ-ron và học sâu (161–182)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 161 | 20 | **C. Quy định mức đóng góp của xᵢ vào tổng có trọng số** | Hạng tử wᵢxᵢ là phần đóng góp của đầu vào i. Trọng số chi phối độ lớn và hướng đóng góp. |
| 162 | 20 | **D. Tạm thời vô hiệu hóa ngẫu nhiên một số đơn vị để giảm phụ thuộc quá mức** | Dropout trong huấn luyện tạm đặt đầu ra của một số đơn vị được chọn ngẫu nhiên về 0 để giảm sự phụ thuộc giữa chúng. |
| 163 | 20 | **A. Một giá trị dự đoán số** | Hồi quy một mục tiêu thường dùng một đầu ra số, chẳng hạn một nút đầu ra tuyến tính. |
| 164 | 20 | **B. Bước cập nhật vượt qua vùng nghiệm tốt và làm quá trình học dao động** | Learning rate lớn làm bước cập nhật dài, có thể nhảy qua vùng cực tiểu và làm loss dao động hoặc phân kỳ. |
| 165 | 20 | **C. 2,8** | w mới = 3 − 0,1 × 2 = 2,8. |
| 166 | 20 | **A. Bằng 0 khi z âm, bằng z khi z không âm** | ReLU(z) = max(0, z), nên z âm cho 0 và z không âm được giữ nguyên. |
| 167 | 21 | **B. 5** | z = 2 × 3 + (−1) × 2 + 1 = 5. |
| 168 | 21 | **D. Dữ liệu chuỗi có thứ tự** | RNN cập nhật trạng thái theo từng phần tử, giúp xử lý chuỗi có thứ tự như văn bản hoặc chuỗi thời gian. |
| 169 | 21 | **A. Nhận biểu diễn dữ liệu đầu vào** | Input layer nhận và chuyển biểu diễn đầu vào cho các lớp tiếp theo. |
| 170 | 21 | **C. Giữa input layer và output layer** | Hidden layer là lớp xử lý trung gian giữa lớp đầu vào và lớp đầu ra. |
| 171 | 21 | **C. Dịch tổng có trọng số bằng một hằng số trước activation** | Neuron cộng b vào tổng có trọng số trước activation, nhờ đó có thể dịch ngưỡng kích hoạt. |
| 172 | 21 | **B. Một lượt đi qua toàn bộ tập train** | Một epoch thường là một lượt xử lý toàn bộ tập huấn luyện, có thể gồm nhiều batch. |
| 173 | 21 | **C. Để có khả năng biểu diễn quan hệ phi tuyến phức tạp** | Nếu mọi lớp chỉ làm phép biến đổi affine, hợp thành của chúng vẫn affine. Activation phi tuyến giúp biểu diễn quan hệ phức tạp. |
| 174 | 21 | **B. Đầu ra rời rạc theo ngưỡng bật/tắt** | Step function so đầu vào với một ngưỡng rồi trả về mức rời rạc, chẳng hạn 0 hoặc 1. |
| 175 | 21 | **D. Hướng ngược gradient của hàm cần tối thiểu hóa** | Gradient chỉ hướng tăng nhanh nhất cục bộ. Gradient descent trừ một bội của gradient để tìm giá trị loss thấp hơn. |
| 176 | 22 | **C. Mức sai lệch giữa dự đoán và mục tiêu cần học** | Loss lượng hóa mức dự đoán lệch so với mục tiêu mà mô hình cần học. |
| 177 | 22 | **D. 5** | Một lượt qua 100 mẫu với 20 mẫu mỗi batch có 100 / 20 = 5 batch, nên có 5 iteration. |
| 178 | 22 | **D. CNN** | CNN học mẫu không gian qua các bộ lọc áp dụng trên những vùng cục bộ của ảnh. |
| 179 | 22 | **C. Mạng có thể tự học các biểu diễn hữu ích từ dữ liệu** | Representation learning cho phép mô hình học các đặc trưng hữu ích trực tiếp từ dữ liệu. |
| 180 | 22 | **A. Gradient của loss theo các tham số trong mạng** | Backpropagation dùng quy tắc dây chuyền để tính đạo hàm của loss theo các tham số trong mạng. |
| 181 | 22 | **A. (0,1)** | Với z hữu hạn, exp(−z) dương và hữu hạn. Vì vậy sigmoid(z) = 1 / (1 + exp(−z)) nằm giữa 0 và 1. |
| 182 | 22 | **B. Từ input qua các lớp tới output** | Forward pass tính lần lượt biểu diễn ở các lớp từ đầu vào tới đầu ra dự đoán. |

### AI hiện đại và AI có trách nhiệm (183–200)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 183 | 22 | **B. Đối chiếu nội dung và trích dẫn với nguồn thực tế** | Cần xác minh trích dẫn có thật, rồi xem nội dung nguồn có thực sự hỗ trợ từng nhận định được dẫn hay không. |
| 184 | 22 | **B. Kiểm tra quy định, quyền sử dụng và giảm thiểu dữ liệu nhạy cảm** | Cần xác minh quyền xử lý và điều kiện sử dụng công cụ, rồi giới hạn dữ liệu đưa vào ở mức cần thiết. |
| 185 | 23 | **C. Multimodal AI** | Văn bản và hình ảnh là hai loại đầu vào khác nhau. Hệ thống sử dụng cả hai nên là AI đa phương thức. |
| 186 | 23 | **B. Người phụ trách có thể xem xét, sửa hoặc bác bỏ đề xuất và quyết định cuối cùng** | Người phụ trách phải có quyền đánh giá, can thiệp và quyết định cuối cùng đối với đề xuất của AI. |
| 187 | 23 | **A. Được huấn luyện trên dữ liệu rộng và có thể thích nghi cho nhiều tác vụ** | Foundation model được huấn luyện trên dữ liệu rộng và có thể thích nghi cho nhiều nhiệm vụ. |
| 188 | 23 | **D. Dữ liệu, thuật toán hoặc quy trình phát triển và sử dụng** | Thiên lệch có thể đến từ lấy mẫu, gán nhãn, lựa chọn thuật toán, mục tiêu hoặc cách đưa hệ thống vào sử dụng. |
| 189 | 23 | **C. Sai lệch giữa các nhóm có thể bị che khuất bởi kết quả tổng hợp** | Kết quả tổng hợp có thể che khuất nhóm có tỷ lệ lỗi cao. Đánh giá theo nhóm giúp phát hiện chênh lệch. |
| 190 | 23 | **C. Để đánh giá hệ thống theo nhiệm vụ và rủi ro thực tế** | Mục tiêu xác định nhiệm vụ cần đánh giá, tiêu chí chất lượng phù hợp và hậu quả khi hệ thống sai. |
| 191 | 23 | **B. Mức độ hậu quả nếu hệ thống sai trong ngữ cảnh sử dụng** | Đánh giá rủi ro cần xét hậu quả khi có lỗi trong ngữ cảnh thực tế, cùng khả năng xảy ra lỗi nếu có thể ước lượng. |
| 192 | 23 | **A. Security** | Kiểm soát truy cập giới hạn đối tượng có thể dùng hệ thống hoặc dữ liệu, thuộc bảo mật. |
| 193 | 23 | **A. Hạn chế nguy cơ hệ thống gây hại trong sử dụng** | Safety tập trung vào hạn chế các nguy cơ gây hại phát sinh khi hệ thống được vận hành. |
| 194 | 24 | **A. Ngữ cảnh token đã có và dự đoán của mô hình** | Mô hình điều kiện hóa theo ngữ cảnh token đã có để dự đoán phân phối token kế tiếp. |
| 195 | 24 | **A. Hiểu lý do phù hợp đằng sau kết quả hoặc quyết định** | Explainability giúp người dùng hiểu các căn cứ liên quan tới kết quả hoặc quyết định của hệ thống. |
| 196 | 24 | **A. Tái định danh** | Tái định danh xảy ra khi liên kết dữ liệu với thông tin bổ sung để tìm lại danh tính cá nhân. |
| 197 | 24 | **C. Giữ đúng ý chính và không thêm thông tin không được nguồn hỗ trợ** | Bản tóm tắt trung thành giữ đúng các ý chính và chỉ đưa các nhận định có căn cứ trong tài liệu. |
| 198 | 24 | **D. Các nhiệm vụ và loại lỗi có mục tiêu, hậu quả khác nhau** | Thước đo phụ thuộc mục tiêu và chi phí của từng loại lỗi. Chẳng hạn ứng dụng có chi phí bỏ sót cao có thể ưu tiên recall. |
| 199 | 24 | **A. Hallucination** | Hallucination là trường hợp mô hình sinh ra nội dung có vẻ đúng nhưng thiếu căn cứ, như mã văn bản không tồn tại. |
| 200 | 24 | **C. Large Language Model** | LLM là viết tắt của Large Language Model, tức mô hình ngôn ngữ lớn. |

## Phần II · Bài tập trả lời ngắn

### Breadth-First Search (201–210)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 201 | 25 | **4 cạnh** | BFS từ S lần lượt có các lớp {A, D}, {B, E}, {C, F}, rồi gặp G ở lớp 4 qua S → A → B → C → G. |
| 202 | 25 | **3 cạnh** | P → Q → T → V và P → R → U → V đều có 3 cạnh. Không có đường tới V ở hai lớp đầu. |
| 203 | 25 | **S → B → G** | Sau khi xét A và B ở lớp 1, BFS phát hiện G từ B ở lớp 2. Đường qua A mất 4 cạnh. |
| 204 | 25 | **S → B → D → G** | B vào queue trước C nên D vào trước E. D phát hiện G trước, và nút G không được thêm lại từ E. |
| 205 | 25 | **\[C, B\]** | Mở rộng S tạo \[A, C\]. Lấy A ở đầu rồi thêm B ở cuối tạo \[C, B\]. |
| 206 | 25 | **S, A, B, C, D, E** | Queue lấy theo từng lớp. Sau S là A, B, rồi C, D, cuối cùng E do C sinh. |
| 207 | 25 | **3** | S ở độ sâu 0, A và B ở độ sâu 1, C ở độ sâu 2 và D ở độ sâu 3. |
| 208 | 25 | **2 cạnh** | S → A → B gồm 2 cạnh, ngắn hơn nhánh S → C → D → E → B gồm 4 cạnh. |
| 209 | 25 | **\[N, P, Q, R\]** | Lấy M khỏi đầu queue rồi thêm Q, sau đó R ở cuối. |
| 210 | 25 | **\[C\]** | A phát hiện C trước, B không thêm C lần nữa. D chỉ được sinh khi mở rộng C. |

### Uniform-Cost Search (211–220)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 211 | 26 | **9** | Đi qua A có chi phí 3 + 6 = 9, thấp hơn cạnh trực tiếp giá 12. |
| 212 | 26 | **S → B → G** | Đường qua B tốn 5 + 2 = 7, còn đường qua A tốn 1 + 9 = 10. |
| 213 | 26 | **6** | Qua S → B → A → G tốn 2 + 1 + 3 = 6, thấp hơn 7 khi đi qua cạnh S → A và 10 khi đi thẳng từ B đến G. |
| 214 | 26 | **B** | B có g = 4, nhỏ nhất trong các giá trị 11, 4, 7, 9. |
| 215 | 26 | **9** | Đường tới X qua Y có chi phí g(Y) + 4 = 5 + 4 = 9. Vì 9 < 14 nên cập nhật g(X) thành 9. |
| 216 | 26 | **S → A → B → G** | S → A → B → G tốn 2 + 3 + 2 = 7. Hai đường còn lại khả dụng tốn 8 và 12. |
| 217 | 26 | **C** | Sau khi mở rộng S và A, frontier còn B với g = 7 và C với g = 4 + 2 = 6, nên lấy C. |
| 218 | 26 | **11** | G ban đầu có g = 15. Đường S → A → B → G hạ g xuống 6 + 2 + 3 = 11 trước khi lấy G ra. |
| 219 | 26 | **9** | Đường mới đến G qua A có g = 5 + 4 = 9. Vì 9 < 13 nên cập nhật. |
| 220 | 26 | **8** | Đường qua A, B tốn 2 + 2 + 4 = 8. Đường qua C tốn 5 + 4 = 9, nên UCS trả về 8. |

### A* Search (221–230)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 221 | 27 | **15** | A\* tính f(N) = g(N) + h(N) = 6 + 9 = 15. |
| 222 | 27 | **B** | f(A) = 12, f(B) = 9, f(C) = 10. A\* lấy B vì có f nhỏ nhất. |
| 223 | 27 | **6** | Từ f(M) = g(M) + h(M) suy h(M) = 17 − 11 = 6. |
| 224 | 27 | **9** | g(P) = f(P) − h(P) = 14 − 5 = 9. |
| 225 | 27 | **13** | Đi qua A cho g(B) = 4 + 3 = 7. Cộng h(B) = 6 được f(B) = 13. |
| 226 | 27 | **A** | f(A) = 8 + 1 = 9 và f(B) = 2 + 10 = 12. A có f nhỏ hơn. |
| 227 | 27 | **11** | Đường rẻ hơn giảm g(X) xuống 7, h vẫn là 4. f(X) = 7 + 4 = 11. |
| 228 | 27 | **M, K, L** | f(K) = 11, f(L) = 14 và f(M) = 7. Ưu tiên giảm dần nghĩa là lấy f tăng dần: M, K, L. |
| 229 | 27 | **10** | g(B) = 2 + 5 = 7 dọc S → A → B. f(B) = 7 + 3 = 10. |
| 230 | 27 | **19** | f(G) = g(G) + h(G) = 19 + 0 = 19. |

### Minimax (231–240)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 231 | 28 | **7** | Các nút MIN trả về 7 và 4. MAX lấy max(7, 4) = 7. |
| 232 | 28 | **B** | Các giá trị MIN của A, B, C là 2, 5, 3. MAX chọn B với giá trị 5. |
| 233 | 28 | **−3** | MIN chọn lá có utility nhỏ nhất: min(6, −3, 1) = −3. |
| 234 | 28 | **3** | Hai nút MAX trả về max(−2, 4) = 4 và max(1, 3) = 3. Gốc MIN chọn 3. |
| 235 | 28 | **−4** | MIN tại A trả −5 và MIN tại B trả −4. MAX chọn max(−5, −4) = −4. |
| 236 | 28 | **R** | Giá trị ở L là min(9, 1, 5) = 1. Giá trị ở R là min(4, 6, 8) = 4, nên MAX chọn R. |
| 237 | 28 | **3** | Ba nút MIN trả về 0, −1, 3. MAX chọn lớn nhất và đảm bảo utility 3. |
| 238 | 28 | **B** | Ba nút MAX có giá trị 8, 6, 7. MIN chọn B vì 6 nhỏ nhất. |
| 239 | 28 | **4** | Trong nhánh A, MIN chọn lá nhỏ hơn giữa 4 và 9, tức 4. |
| 240 | 28 | **5** | Giá trị MIN của A, B, C là 2, 5, 4. Gốc MAX chọn giá trị 5. |

### Xác suất có điều kiện (241–250)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 241 | 29 | **0,60** | P(A∣B) = P(A ∩ B) / P(B) = 0,15 / 0,25 = 0,60. |
| 242 | 29 | **0,30** | Giới hạn mẫu số ở 80 email có K. Tần suất spam tương ứng là 24 / 80 = 0,30. |
| 243 | 29 | **0,28** | P(A ∩ B) = P(A∣B) × P(B) = 0,7 × 0,4 = 0,28. |
| 244 | 29 | **0,70** | Trong 20 sản phẩm phát cảnh báo, 14 sản phẩm lỗi, nên xác suất cần tìm là 14 / 20 = 0,70. |
| 245 | 29 | **0,60** | P(B∣A) = P(A ∩ B) / P(A) = 0,21 / 0,35 = 0,60. |
| 246 | 29 | **0,40** | P(Y) = P(X ∩ Y) / P(X∣Y) = 0,10 / 0,25 = 0,40. |
| 247 | 29 | **0,45** | Trong 40 bản ghi thuộc B có 18 bản ghi cũng thuộc A, nên P(A∣B) = 18 / 40 = 0,45. |
| 248 | 29 | **0,16** | Điều kiện là A, nên P(B∣A) = P(A ∩ B) / P(A) = 0,08 / 0,5 = 0,16. |
| 249 | 29 | **0,25** | Trong 60 lần có E, H đúng 15 lần. Tần suất có điều kiện là 15 / 60 = 0,25. |
| 250 | 29 | **0,24** | P(M ∩ N) = P(M∣N) × P(N) = 0,8 × 0,3 = 0,24. |

### Return và phần thưởng (251–260)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 251 | 30 | **11** | G = 8 + 0,5 × 6 = 11. |
| 252 | 30 | **6** | G = 2 + 0,5 × 4 + 0,5² × 8 = 2 + 2 + 2 = 6. |
| 253 | 30 | **10** | Với γ = 1, mọi hệ số chiết khấu đều bằng 1. G = −3 + 4 + 9 = 10. |
| 254 | 30 | **4** | G = 5 + 0,25 × (−4) = 5 − 1 = 4. |
| 255 | 30 | **7** | G = −2 + 0,75 × 12 = −2 + 9 = 7. |
| 256 | 30 | **3** | G = 0 + 0,5 × (−2) + 0,5² × 16 = −1 + 4 = 3. |
| 257 | 30 | **B** | G(A) = 6 + 0,5 × 0 = 6. G(B) = 2 + 0,5 × 10 = 7, nên B lớn hơn. |
| 258 | 30 | **4** | Với γ = 0 chỉ giữ phần thưởng đầu tiên. G = 4 + 0 × 6 + 0² × (−2) = 4. |
| 259 | 30 | **A** | Kỳ vọng của A là 5. Kỳ vọng của B là 0,6 × 10 + 0,4 × (−5) = 4, nên A lớn hơn. |
| 260 | 30 | **5** | Kỳ vọng là 0,75 × 8 + 0,25 × (−4) = 6 − 1 = 5. |

### Đánh giá mô hình học máy (261–270)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 261 | 31 | **85%** | Accuracy = 34 / 40 × 100% = 85%. |
| 262 | 31 | **80%** | Có 75 − 15 = 60 mẫu dự đoán đúng. Accuracy = 60 / 75 × 100% = 80%. |
| 263 | 31 | **184 mẫu** | Số mẫu đúng = 0,92 × 200 = 184. |
| 264 | 31 | **90%** | Có 16 + 20 = 36 dự đoán đúng trên 40 mẫu. Accuracy = 36 / 40 × 100% = 90%. |
| 265 | 31 | **75%** | Precision dùng tổng số dự đoán dương tính: 18 / (18 + 6) × 100% = 75%. |
| 266 | 31 | **70%** | Recall dùng tổng số mẫu thực sự dương tính: 21 / (21 + 9) × 100% = 70%. |
| 267 | 31 | **80%** | Trong 25 email được dự đoán là spam, có 20 email là spam thật. Precision = 20 / 25 × 100% = 80%. |
| 268 | 31 | **80%** | Trong 60 email spam thật, bộ lọc phát hiện đúng 48. Recall = 48 / 60 × 100% = 80%. |
| 269 | 31 | **B** | A đúng 66 / 80 = 82,5%. B đúng 68 / 80 = 85%, vì B chỉ sai 12 mẫu. |
| 270 | 31 | **3 dự đoán** | Số dự đoán sai bằng tổng số mẫu trừ số dự đoán đúng: 60 − 57 = 3. |

### Mạng nơ-ron (271–280)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 271 | 32 | **1** | z = 0,5 × 4 + (−1) × 3 + 2 = 2 − 3 + 2 = 1. |
| 272 | 32 | **3** | z = 0,4 × 5 + 1,5 × 2 − 2 = 2 + 3 − 2 = 3. |
| 273 | 32 | **2,5** | z = 2 × 1 + (−1) × 2 + 0,5 × 3 + 1 = 2,5. |
| 274 | 32 | **0** | z = (−1) × 2 + 0,5 × 6 − 3 = −2. ReLU(−2) = 0. |
| 275 | 32 | **5** | z = 2 × 3 + (−0,5) × 4 + 1 = 5. Vì z dương, ReLU trả 5. |
| 276 | 32 | **0** | ReLU lấy max(0, z), nên giá trị âm −0,8 cho đầu ra 0. |
| 277 | 32 | **3** | Phần tổng có trọng số là 1,5 × 2 + 0,5 × 4 = 5. Để z = 8, cần b = 8 − 5 = 3. |
| 278 | 32 | **4** | Thế số được 12 = 2w₁ + 3 × 1 + 1. Do đó 2w₁ = 8 và w₁ = 4. |
| 279 | 32 | **0** | z = 2 × 1 + (−1) × 2 + 0 = 0. ReLU(0) = 0. |
| 280 | 32 | **Hai output bằng nhau** | P cho ReLU(2 × 3 − 1) = 5. Q cho ReLU(1 × 3 + 2) = 5. |

### CSP (281–285)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 281 | 33 | **Vàng** | C kề cả A lẫn B nên không dùng đỏ hay xanh. Miền màu còn vàng. |
| 282 | 33 | **{3}** | X = 1 loại 1 khỏi miền Y, còn Z = 2 loại 2. Chỉ còn {3}. |
| 283 | 33 | **{1, 3}** | N phải thi ca 2, nên M bỏ ca 2 và còn hai ca 1, 3. |
| 284 | 33 | **(2, 1, 2)** | A = 2 buộc B = 1. B = 1 lại buộc C = 2. Không có ràng buộc A ≠ C. |
| 285 | 33 | **1 ràng buộc** | P = Q = 1 vi phạm P ≠ Q. R = 3 khác cả P và Q nên hai ràng buộc kia đều thỏa. |

### Logic mệnh đề (286–290)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 286 | 33 | **Sai** | Trong logic mệnh đề, kéo theo chỉ sai ở trường hợp tiền đề đúng và hậu đề sai, đúng như phép gán này. |
| 287 | 33 | **Đúng** | P sai nên ¬P đúng. Phép tuyển của đúng với sai cho đúng. |
| 288 | 33 | **Đúng** | P đúng nên P ∨ Q đúng. Hội với R đúng cho kết quả đúng. |
| 289 | 33 | **Sai** | Q đúng nên P ∨ Q đúng. Lấy phủ định thu được sai. |
| 290 | 33 | **Sai** | P đúng và Q sai nên P → Q sai. Tuyển với R sai cho kết quả sai. |

### Định lý Bayes (291–295)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 291 | 34 | **0,40** | Theo Bayes, P(H∣E) = 0,2 × 0,6 / 0,3 = 0,40. |
| 292 | 34 | **0,80** | Theo Bayes, P(A∣B) = 0,4 × 0,5 / 0,25 = 0,80. |
| 293 | 34 | **0,26** | Theo xác suất toàn phần, P(E) = 0,8 × 0,1 + 0,2 × 0,9 = 0,08 + 0,18 = 0,26. |
| 294 | 34 | **40%** | P(E) = 0,8 × 0,25 + 0,4 × 0,75 = 0,50. Theo Bayes, P(H∣E) = 0,20 / 0,50 = 40%. |
| 295 | 34 | **0,30** | Theo xác suất toàn phần, P(K) = 0,9 × 0,2 + 0,15 × 0,8 = 0,18 + 0,12 = 0,30. |

### k-Nearest Neighbors (296–300)

| Câu | Trang PDF | Đáp án | Giải thích ngắn |
| ---: | ---: | --- | --- |
| 296 | 34 | **A** | A có 2 phiếu và B có 1 phiếu trong ba hàng xóm. Nhãn dự đoán là A. |
| 297 | 34 | **Không đạt** | Chỉ xét A, B, C, với khoảng cách 1, 2, 3. Hai trong ba mẫu mang nhãn Không đạt. |
| 298 | 34 | **5** | Khoảng cách Euclid là √((5 − 2)² + (7 − 3)²) = √(9 + 16) = 5. |
| 299 | 34 | **Xanh** | Mẫu mới cách A 3 đơn vị và cách B 1 đơn vị. Với k = 1, lấy nhãn Xanh của B. |
| 300 | 34 | **Y** | Y có 3 phiếu và X có 2 phiếu trong năm hàng xóm. Nhãn đa số là Y. |
