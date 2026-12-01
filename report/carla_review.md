# Report review lô ảnh CARLA

Đối chiếu 30 ảnh RGB 960 × 540 px với kịch bản S-01, ảnh overlay và dữ liệu từng đối tượng. Các số phần trăm visibility là tỷ lệ diện tích nhìn thấy theo nhãn mô phỏng. Độ sáng trong ảnh và kích thước box được đánh giá riêng. Kiểm tra dữ liệu cho thấy box khớp biên mask instance, diện tích pixel và mã lớp trong cả 30 ảnh. [Kịch bản S-01](../SCENARIO.md) · [Mô tả nhãn](../labels_carla/README.md) · [Dữ liệu đối tượng](../labels_carla/objects.json)

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- **Hiện trạng** — Xe buýt trắng xanh chắn ngang vạch vàng kép, người áo nâu đã bước qua phần giữa thân xe về phía làn đối diện. Nền trời tối nhưng mặt đường trước tòa nhà đỏ chỉ có vài mảng bóng sáng, khó thấy mưa đang rơi. Ngoài hai chủ thể chính, đường trống trong khung.
- **Nhận xét nhãn** — Mask `bus #1` tách đúng bánh, gương và đường viền người đứng trước thân xe. Box người 42 × 128 px, visibility 100%, sát từ đầu đến chân. Các `car` có box rỗng nên không tạo nhãn nhìn thấy.
- **Cần cải thiện kịch bản** — Giữ khung giữa pha băng đường. Với cùng vị trí, thêm mốc người vừa ra khỏi đuôi xe và một ô tô trên làn đối diện ở khoảng 18–22 m để kiểm tra độ che khuất của cả hai lớp.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- **Hiện trạng** — Cành và thân cây ở vỉa trái che phần đuôi xe buýt. Bánh sau nằm ngay ranh giới vỉa. Người đã tới gần đầu xe phía tường đá, toàn thân còn thấy. Quầng đèn và vệt lóe dưới gầm gợi đường ẩm.
- **Nhận xét nhãn** — Mask xe buýt khoét đúng vùng tán cây, visibility 93,8%. Box vẫn chứa nền ở góc trái vì lấy biên ngoài của phần còn thấy. Mask `person #3` liền từ đầu đến giày. Không thấy ô tô nhận diện được dù metadata có 29 `car`.
- **Cần cải thiện kịch bản** — Dời vị trí đặt xe 1,5 m về lòng đường và thử góc 70° so với trục làn để tránh đè vỉa, sau đó lấy một biến thể giữ cây ở tiền cảnh nhưng cho người ló ra cạnh đuôi xe.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- **Hiện trạng** — Xe buýt chắn gần vuông góc ở giao lộ có đèn đỏ và tòa nhà trắng. Người đang qua gần vạch vàng kép. Đèn đường rọi đều nên hình người vẫn dễ thấy. Làn đường sáng, dấu mưa yếu và xung quanh vắng.
- **Nhận xét nhãn** — Hai box bao phần thân lớn và người khá sát, mask người không lẫn bánh sau dù hai vùng ở gần nhau. Visibility `bus #1` 98,7%, `person #3` 99,9%. Không thấy xe con rõ để bổ sung box.
- **Cần cải thiện kịch bản** — Đặt một xe con chờ đèn cách vạch dừng 2–4 m, trong làn cắt ngang còn thấy ngoài đầu bus. Lấy cặp khung trước và sau khi người bước tới vạch giữa.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- **Hiện trạng** — Người ở mép vỉa trái, ngay trước bánh sau xe buýt. Thân cây cắt một phần đuôi buýt. Xe đỏ nằm ở nhánh phải cạnh tường đá. Có chùm đèn trên mặt ẩm, mật độ thấy được vẫn chỉ ba đối tượng.
- **Nhận xét nhãn** — Mask buýt chừa thân cây, visibility 92,6%. Box sát ba mép còn lại và bao đúng gương. `car #16` 129 × 39 px và người 44 × 123 px đều nhìn đủ để giữ.
- **Cần cải thiện kịch bản** — Tăng khoảng trống giữa đuôi bus và cây lên ít nhất 1 m. Bố trí thêm một người ở phía khuất sau đuôi, lấy khung khi người này mới lộ khoảng 30–50% diện tích.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- **Hiện trạng** — Xe buýt rất lớn, đầu xe gần vỉa lát gạch và các bồn hoa. Người hiện rõ ngay giữa làn. Xe khác hầu như bị gầm và thân buýt che. Mặt đường phản sáng nhẹ dưới đèn.
- **Nhận xét nhãn** — Box và mask người 46 × 156 px bám dáng đứng trước xe buýt. `car #4` chỉ còn một dải 77 × 5 px dưới gầm, visibility 1,2%. Giữ mask gốc và bỏ box đó ở bản huấn luyện ảnh nếu áp dụng ngưỡng 20 × 20 px.
- **Cần cải thiện kịch bản** — Lùi xe gắn camera thêm khoảng 4 m và đặt cả bốn bánh bus trên mặt đường. Dịch xe con lệch 1–1,5 m để có thêm khung lộ đầu hoặc đuôi với chiều cao thấy được trên 20 px.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- **Hiện trạng** — Xe buýt chắn đoạn cong trước nhà trắng có mái đỏ. Người áo nâu đang qua làn bên phải. Đèn tạo dải sáng sát lề, nền tối nhưng không thấy mưa rõ. Cả lối cong phía sau gần như bị thân buýt chặn.
- **Nhận xét nhãn** — Mask xe buýt theo dáng mái, bánh và gương. Box người 44 × 138 px ôm đủ tay chân. Vùng đèn trên mặt đường nằm ngoài mask xe. Không thấy ô tô rõ ngoài hai chủ thể.
- **Cần cải thiện kịch bản** — Xoay bus còn khoảng 55–65° so với hướng camera và bố trí một xe con trên đoạn cong sau bus, để vừa giữ ca chắn tầm nhìn vừa có mô-típ khác cảnh buýt nằm ngang.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- **Hiện trạng** — Tại giao lộ trước tòa nhà gạch đỏ, một ô tô xanh lộ ở mép trái và có ánh đèn phản nhẹ dưới gầm buýt. Người chính ở gần giữa hai bánh, nhìn được toàn thân. Mưa chỉ thể hiện yếu qua bề mặt đường.
- **Nhận xét nhãn** — Mask người và bus tách rõ. `car #12` chạm biên trái (x = 0), vẫn đủ thân và bánh để giữ với cờ cắt khung. `car #7` 82 × 18 px, visibility 18,3%, là mảnh dưới gầm nên lọc khỏi tập box cơ bản.
- **Cần cải thiện kịch bản** — Dời xe con bên trái sâu thêm khoảng 3 m theo hướng vào khung và lấy một cặp ảnh có/không cắt biên. Cho xe phía sau bus chạy vào khe bên hông để ghi cả pha còn thấy nửa đầu xe.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- **Hiện trạng** — Xe buýt ngang trong hầm, người đã ra khỏi vùng cột tối bên trái, đứng trước bánh sau. Tường gạch và đèn hầm sáng gắt, sàn loang phản xạ rõ. Bối cảnh có mái che nên chỉ thể hiện mặt đường ướt.
- **Nhận xét nhãn** — Bus 98,6% và người 100% có viền mask phù hợp phần thấy được. `car #2` chỉ là mảnh 38 × 9 px ở chân cột, visibility 3,1%. Lọc box nhỏ khi huấn luyện, giữ một bản nhãn gốc để phân tích.
- **Cần cải thiện kịch bản** — Giữ một mẫu hầm ướt. Thêm cặp khung ở cửa hầm cách mép mái khoảng 5 m, một khung khi người còn một phần sau cột và một khung khi người đã ra vào vùng đèn.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- **Hiện trạng** — Người gần vạch trắng bên phải, phía trước xe buýt chắn đường cong cạnh dãy nhà sáng. Mặt đứng trắng rất nổi so với trời tối. Đường bóng nhẹ, không có xe nền rõ. Bánh trước bus nhìn sát mép vỉa.
- **Nhận xét nhãn** — Box bus bao gương ở đầu xe, mask bám mái và bánh. Box người 43 × 133 px bám tư thế đang bước. Các hình trong kính khó tách khỏi ghế hoặc nền nhìn xuyên, chưa đủ căn cứ thêm nhãn người.
- **Cần cải thiện kịch bản** — Đặt bus cách bó vỉa tối thiểu 0,5 m ở phía bánh trước và lấy thêm một góc 45–60° trên xe rẽ, giữ vị trí người sát vạch trắng để so sánh độ che.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- **Hiện trạng** — Xe buýt cắt ngang một cua trong khu nhà thấp, đầu xe sát dải cỏ bên phải. Người hiện rõ gần bánh sau. Vệt loang trên nhựa khá phẳng và chỉ có hai đối tượng chính.
- **Nhận xét nhãn** — Mask xe buýt không tô dải cỏ giữa gầm với bó vỉa. Visibility bus 98,0%, người 100% với box 45 × 129 px. Không có xe con nào nhìn thấy.
- **Cần cải thiện kịch bản** — Đặt bus theo quỹ đạo cua thay vì một tư thế ngang cố định, lưu các khung ở góc 45°, 60° và 75°. Đặt thêm một xe con ở đoạn ra cua để kiểm tra còn khoảng nhìn bên đầu xe.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- **Hiện trạng** — Tại đoạn thẳng có tường gạch và cây bên phải, bus và người băng ngang tương đối nhỏ hơn các khung áp sát. Có mảng phản xạ từng đốm dưới đèn, vài mảng nhựa có biên thẳng khá rõ, ít dấu mưa rơi.
- **Nhận xét nhãn** — Hai mask gọn theo bánh và chân người, không ăn vào cột đèn phải. Box người 38 × 115 px và bus 544 × 239 px đủ lớn. Không thấy vật mục tiêu thứ ba.
- **Cần cải thiện kịch bản** — Giữ khoảng cách này làm đối chứng, thử ướt mặt đường ở mức 45 và 80 tại cùng góc, bật đối chiếu đèn pha để xem nền ướt còn tạo tương phản tự nhiên dưới dãy đèn đường.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- **Hiện trạng** — Buýt gần camera và lệch trái trên đoạn chung cư có ban công cong. Người đi qua ngay trước bánh sau ở vạch chia làn. Có một dải sáng chạy sát lề phải nhưng không thấy xe con hoặc người khác.
- **Nhận xét nhãn** — Box buýt rộng 680 px, visibility 97,8%. Mask không lẫn với mặt dựng chung cư. Người 52 × 146 px còn thấy đủ dù áo sẫm trùng vùng sát bánh. Không tạo box cho các actor không lộ pixel.
- **Cần cải thiện kịch bản** — Đặt thêm vị trí camera xa bus hơn 4–6 m, giữ người ở cùng pha đi qua vạch. Thử một ô tô chờ trên khoảng làn mở bên phải để ảnh có lớp `car` rõ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- **Hiện trạng** — Xe buýt gần tường đá bên phải, đèn tạo vệt tròn rất sáng trên tường. Người ở giữa làn, xe phía sau chỉ lộ ở mép đuôi và dưới gầm. Mặt đường có phản sáng nhưng vệt mưa khó nhận.
- **Nhận xét nhãn** — Bus và người có biên rõ, `car #17` 23 × 29 px lộ cạnh đuôi với visibility 26,5% nên giữ như box khó. `car #2` 80 × 6 px, visibility 2,8%, chỉ còn dải mỏng dưới thân và nên lọc khi huấn luyện box.
- **Cần cải thiện kịch bản** — Tạo biến thể đèn pha chiếu thấp và chừa 0,75–1 m giữa đầu bus với tường. Cho xe `#17` dịch ra dọc nhánh trái khoảng 2 m để thấy thêm thân, lấy ở cả hai pha.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- **Hiện trạng** — Xung quanh bus chắn ngang có cột đèn trái và xe thể thao đỏ ở nhánh phải dưới tường chiếu sáng. Người qua gần bánh sau và xe đỏ bị mép khung cắt nhẹ. Mặt đường có vùng sáng từ đèn xe.
- **Nhận xét nhãn** — Mask `car #14` giữ cả phần thân còn nằm trong ảnh. Box 181 × 59 px kết thúc đúng tại x = 960. Hai box chính sát hình, visibility người 100%. Giữ xe đỏ với ghi nhận cắt khung.
- **Cần cải thiện kịch bản** — Dùng cùng giao lộ và lấy thêm khung khi xe đỏ đi vào trong ảnh khoảng 2–3 m, hoặc camera lệch phải 0,5 m. So sánh xe con thấy trọn thân với mẫu hiện tại.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- **Hiện trạng** — Người gần đầu xe bên phải, phía sau là tường đá sáng. Bánh sau bus nằm sát mép vỉa cao của dải bên trái, vị trí đỗ thiếu tự nhiên. Dù cấu hình có nhiều actor, mặt đường trước camera chỉ thấy một bus và một người.
- **Nhận xét nhãn** — Mask người tách khỏi bánh trước và vẫn đủ giày. Visibility bus 98,1%, người 99,9%. Cả 30 mục `car` không có pixel trong ảnh. Không có dấu hiệu box bị bỏ sót trên phần làn còn thấy.
- **Cần cải thiện kịch bản** — Đặt điểm đỗ hoàn toàn trên lòng đường, kiểm tra độ cao bánh bằng raycast trước khi chụp. Chủ động cho 2 xe con xuất hiện ngoài vùng silhouette của bus trong 15–25 m trước camera.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- **Hiện trạng** — Ngoài người đang băng sát đầu bus còn có người áo xanh đứng trên vỉa phải, trước ghế và thùng rác. Hai người có dáng và khoảng cách khác nhau, đều hiện rõ. Đèn phản dưới gầm. Không thấy ô tô khác.
- **Nhận xét nhãn** — Mask `person #3` sát thân, `person #7` 53 × 187 px tách đúng khỏi ghế và cây. Hai người gần 100% visibility. Box của người đứng vỉa chồng nhẹ box buýt ở mép nhưng các mask tách nhau.
- **Cần cải thiện kịch bản** — Giữ người đứng vỉa làm đối chứng. Dời lộ trình người phụ 1–2 m về cạnh khuất của đầu bus để thêm một pha chỉ còn lộ nửa người, đồng thời giữ khung đang có.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- **Hiện trạng** — Người đang băng ở bên trái vạch vàng, dáng sẫm trùng nền bánh sau. Xe buýt chiếm phần giữa. Tường gạch kéo dài phía phải và mặt nhựa có mảng sáng tối khá vuông. Đường vắng.
- **Nhận xét nhãn** — Mask đỏ phân biệt người với bánh sau dù RGB ít tương phản. Box 53 × 148 px sát, visibility người 100%. Bus 98,4%, phần gương và bánh vẫn nằm đúng box.
- **Cần cải thiện kịch bản** — Giữ mẫu áo tối dưới đèn yếu rồi đổi blueprint/quần áo người và chạy chiều băng ngược. Dịch điểm lấy mẫu sang khi người mới vượt khỏi mép trái của xe buýt.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- **Hiện trạng** — Bus chắn gần hết đường cạnh hàng rào trắng và cây rậm. Người đang băng ở bên trái mũi tên rẽ phải, thấy rõ dưới đèn. Phản chiếu trên nhựa rõ ở tiền cảnh nhưng xung quanh không có xe hoặc người khác dễ thấy.
- **Nhận xét nhãn** — Bus rộng 726 px, lớn nhất trong 30 ảnh, mask sát viền và lược vùng người đi trước. Box người 52 × 163 px còn đủ chân. Giữ cả hai nhãn.
- **Cần cải thiện kịch bản** — Thêm vị trí chụp khi camera xa bus hơn 5 m để mở cả dải vỉa. Cho một người đi vào từ chỗ hàng rào phía phải ở các mốc bắt đầu, lọt sau bus và lộ trở lại.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- **Hiện trạng** — Giao lộ rộng có cụm đèn đỏ và nhà mặt phố. Người nhìn nghiêng gần vạch ngang, thân rất hẹp trên nền sẫm. Thân bus chắn ngang nhưng cả giao lộ vắng. Có đốm phản sáng gần giữa đường.
- **Nhận xét nhãn** — Box 27 × 126 px phản ánh đúng dáng nhìn nghiêng, mask không bị đứt hoặc dính vào xe dù chiều ngang nhỏ. Giữ người với visibility 100%. Đèn tín hiệu là nền.
- **Cần cải thiện kịch bản** — Đổi lộ trình đi bộ thành cắt làn khoảng 60° rồi 90°, lấy thêm khung vai xoay về camera ở cùng vị trí. Cho một sedan chờ trước đèn đỏ ở nhánh cắt ngang còn thấy được.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- **Hiện trạng** — Dầm cầu sáng vàng phía trên và trụ lớn bên phải tạo nền khác rõ. Người nhìn đủ thân trước bánh đầu xe buýt, xe nằm ngang và đầu gần trụ. Mặt đường loang nhẹ, mái cầu làm hạn chế dấu mưa trực tiếp.
- **Nhận xét nhãn** — Mask bus theo phần vỏ và bánh, không kéo sang trụ. Người 41 × 128 px có đủ chân tay. Không thấy xe con ngoài phần đường hai bên.
- **Cần cải thiện kịch bản** — Dịch điểm sự kiện 5–8 m ra mép cầu, lấy một khung có dầm che và một khung ngoài trời với mưa rọi qua đèn. Giữ khoảng hở 1 m giữa đầu xe và trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- **Hiện trạng** — Người gần vạch vàng kép lệch trái. Đầu ô tô xanh đậm lộ cạnh đuôi bus và chiếu vệt đèn trắng lên mặt đường. Có đèn đỏ và kết cấu cầu ở xa, thêm được tình huống xe con bị che thật.
- **Nhận xét nhãn** — `car #4` 129 × 77 px vẫn phân biệt được đầu xe, visibility 58%, nên giữ và đánh dấu bị che. `car #2` chỉ 6 × 2 px và 0,1% nên lọc. Mask bus và người tách hai dáng sát bánh.
- **Cần cải thiện kịch bản** — Lấy chuỗi xe xanh tiến dọc nhánh trái ở hạn mức tốc độ thấp để có các pha nhìn thấy khoảng 30%, 60% và gần 100%. Giữ người qua vạch ở pha hiện tại để đối chiếu.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- **Hiện trạng** — Cột hầm chiếm mép trái và cắt đuôi bus. Người bước qua trước bánh bên phải, từ vùng tối sang vùng đèn trắng. Phản sáng tập trung một bên đường, không có dấu mưa trực tiếp dưới trần.
- **Nhận xét nhãn** — Mask xe buýt chừa phần cột dù box còn giao với nền cột, visibility 86,2%. Người 44 × 137 px thấy đủ từ đầu đến chân, nên giữ ca tương phản sáng tối này.
- **Cần cải thiện kịch bản** — Chụp hai vị trí lệch ngang camera ±0,5 m quanh cột. Đồng bộ thêm mốc người vừa ra khỏi rìa bóng cột để có khung người bị che một phần và khung chỉ tối do ánh sáng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- **Hiện trạng** — Cảnh dưới dầm cầu có mặt tiền cửa xanh và bụi cây sáng. Buýt chiếm rộng, bánh trước sát gờ vỉa. Người ở làn giữa lộ hoàn toàn. Mặt nhựa ẩm nhẹ, bố cục vẫn chỉ hai chủ thể chính.
- **Nhận xét nhãn** — Mask xe buýt bao bánh trước tới gương, không tô mặt tiền. Box người 49 × 153 px 100% vẫn tách được dù đứng trên nền thân xe. Không thấy vật mục tiêu nào bị bỏ nhãn.
- **Cần cải thiện kịch bản** — Chuyển điểm dừng sang vị trí cách cửa và gờ vỉa khoảng 0,7–1 m, thử chiếc bus khác màu. Đặt một người đi dọc lề tại mép hàng cây để thêm một độ sâu khác.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- **Hiện trạng** — Cột tối che hẳn đoạn giữa thân bus trong hầm, còn hai đầu xe. Người ở trước chân cột, rất khó nhận ra bằng mắt vì thiếu sáng. Đây là ca che khuất xe rõ nhất của mẫu và cũng có nền phản xạ trên đoạn cong bên phải.
- **Nhận xét nhãn** — Mask bus tách thành hai phần quan sát được và dùng một box 628 × 274 px chung, visibility 66,0%. `person #3` vẫn 100% theo mask hình học dù RGB tối. Giữ nhãn người nếu kiểm tra được viền, đánh giá riêng độ khó ánh sáng.
- **Cần cải thiện kịch bản** — Giữ ca cột nằm giữa và lấy thêm loạt dịch camera 0,5–1 m về hai phía, mục tiêu bus còn thấy khoảng 65%, 80% và trên 90%. Thử tăng chiếu sáng cục bộ ở lối đi bộ để kiểm tra người trong bóng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- **Hiện trạng** — Khung ngoài trời tối có vạch qua đường rõ và đảo cỏ góc phải. Người đang gần mép vạch, xe đỏ chỉ lộ phía đầu bus với dải đèn sáng chạy sang phải. Đây là một trong các khung có bối cảnh băng đường dễ định vị.
- **Nhận xét nhãn** — `car #6` 57 × 36 px và visibility 45,7%, mask bám phần xe đỏ lộ ra nên giữ. `car #2` chỉ 3 × 3 px (0,2%) nên lọc. Người tối nhưng mask 33 × 117 px riêng, không lẫn vạch trắng.
- **Cần cải thiện kịch bản** — Cho tuyến người đi ngay trên vạch qua đường và lấy ba điểm dừng khi chạm vạch, giữa làn và chạm đảo. Thử đèn chiếu sáng vạch để tăng tương phản ở pha đầu.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- **Hiện trạng** — Dầm cầu vàng kéo sâu về trái, nhà tường gạch ở phải. Người đi qua ngay gần vạch giữa trước một bus lớn. Phản chiếu đèn dưới cầu dễ thấy, ô tô ở xa tới mức chỉ còn một đốm trong ảnh.
- **Nhận xét nhãn** — Bus 98,7% và người 100% có mask rõ. `car #4` đạt visibility 100% nhưng box chỉ 9 × 4 px, nên lọc do độ phân giải thấp. Visibility cao ở đây diễn tả ít che khuất, không bảo đảm vật nhận diện được.
- **Cần cải thiện kịch bản** — Đặt ô tô gần hơn dọc đoạn đường dưới cầu cho tới khi box khoảng 30 × 20 px, giữ một bản xe ở xa để đo ảnh hưởng của cự ly. Lấy thêm khung khi người chưa tới giữa làn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- **Hiện trạng** — Vách tối tiền cảnh ăn sâu từ trái, phần đuôi bus khuất sau mép vách. Người đứng sát mép bóng gần vệt phản sáng trên nhựa, chìm vào nền dù còn nguyên dáng. Đầu bus và tường phải rõ nhờ đèn.
- **Nhận xét nhãn** — Mask bus bắt đầu theo mép vách, visibility 79,7%. Box không kéo tới chỗ đuôi bị che. Box người 29 × 131 px có visibility 100% nhưng RGB khó nhìn. Giữ như ca độ tương phản thấp. Không thấy ô tô có cấu trúc đủ rõ.
- **Cần cải thiện kịch bản** — Dịch lối đi của người 0,5–1 m qua mép vách và lấy khung ngay trước, đúng lúc và ngay sau khi ló. Ghép một biến thể có đèn phụ chiếu mặt đường để so sánh che khuất với thiếu sáng.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- **Hiện trạng** — Ở góc chung cư, người chính đã đi tới trước đầu bus còn người mặc áo kẻ đứng xa ở vỉa phải. Hai người ở các độ sâu khác nhau, chưa ai bị xe che. Mặt đường sáng loang, không thấy ô tô khác.
- **Nhận xét nhãn** — Mask người `#29` 40 × 92 px đủ đầu và chân, visibility 99,9%, nên giữ dù sát mép khung. Người `#3` có box 53 × 152 px và tách khỏi đầu bus.
- **Cần cải thiện kịch bản** — Thay hướng đi của người áo kẻ từ chỗ đứng sang đi chếch qua phía khuất trước đầu bus. Lấy các khung nhìn thấy khoảng 40–60% và 100% ở hai cự ly.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- **Hiện trạng** — Xe buýt chắn một giao lộ dưới cột đèn trắng bên phải. Người áo nâu đang qua phía bánh sau, trên mặt đường loang ánh đèn. Cả khoảng mở cạnh bus vẫn vắng, nên cảnh hiện giống pha giữa hành trình lặp lại.
- **Nhận xét nhãn** — Mask người 40 × 131 px bám vai và chân dù màu trùng bánh xe. Box bus 598 × 245 px bao phần gương gần cột, mask không tô cột đèn. Hai nhãn đều đủ lớn.
- **Cần cải thiện kịch bản** — Dùng chu kỳ đèn tín hiệu để lấy mẫu khi người chờ ở lề, bắt đầu ló và đã qua làn. Đặt một car dừng ở phía camera, lệch tâm đủ để không che kín người.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- **Hiện trạng** — Xe buýt chắn đoạn hẹp, đầu xe gần tường phải có đốm sáng gắt. Người ở gần phía đầu bus thấy rõ. Dưới đuôi xe có dải nhỏ lẫn ánh đỏ và phần lớn làn phía sau bị che kín.
- **Nhận xét nhãn** — Mask bus và người khớp dáng. `car #2` 81 × 11 px với visibility 9,4% chỉ thấy phần rất mỏng dưới đuôi. Giữ dữ liệu gốc và lọc box đó khi huấn luyện ảnh.
- **Cần cải thiện kịch bản** — Xoay bus mở khoảng 60° so với hướng camera và cho xe sau nó lùi hoặc lệch ngang khoảng 1,5 m để lộ một góc đầu xe. Hạ cường độ chiếu vào tường để phần thân tối còn đủ chi tiết.

## Tổng kết cả lô

### Ba vấn đề lặp lại

- **Dấu hiệu trời mưa thiếu nhất quán.** Có quầng đèn và mảng phản xạ trên đường ở nhiều ảnh. Hầm (`40394169`, `aa16401a`, `ba18d40f`) cho thấy ẩm và chênh sáng nhưng ít thể hiện mưa trực tiếp. Ảnh ngoài trời như `cac46a37` có bối cảnh đêm rõ. RGB tự nó chỉ cho thấy các dấu hiệu thị giác. Thông số mưa 42, mây 66, sương 12 và góc mặt trời −8° trong S-01 là thông số yêu cầu.
- **Ca người bị khuất rất ít.** Cả 30 khung có `person #3` ở visibility 99,9–100%, chỉ `8a6f0943` và `e04b23dc` có người thứ hai nhìn thấy. Trụ và vách thường che bus, như `ba18d40f` còn 66,0% mask bus, trong khi người khó thấy vì bóng tối. Bus luôn chiếm khoảng 51–76% chiều ngang ảnh. Dáng đi và áo nâu của người chính lặp lại trên nhiều phông nền.
- **Mật độ thực trong góc nhìn thấp.** Có 14 box `car` trong 10/30 ảnh. Nếu lấy 20 × 20 px làm mốc tham chiếu, 8 box có ít nhất một cạnh dưới mốc và chỉ 6 ảnh còn ô tô đủ lớn. Đây là mật độ trong khung camera. Giới hạn 40 xe và 20 người trong S-01 áp dụng cho toàn cảnh mô phỏng. Pack ghi CARLA 0.9.16 và seed 1729. Cần log theo khung để đối chiếu chính xác cự ly 10–12 m, bản đồ và tư thế camera. [Thông tin pack](../data/class_pack/pack.yaml)

### Tình huống còn thiếu

Người vừa ló một phần từ sau xe buýt đỗ, hai người bị che ở các mức khác nhau, và nhiều ô tô còn đủ phần thân để nhận diện trong cùng khung. Cần thêm đoạn qua đường ngoài trời có mưa nhìn thấy rõ, cảnh đêm ngược đèn pha, và vị trí bus đúng làn hoặc đúng ô đỗ để tăng độ tương đồng với dashcam thực tế.

### Đề xuất cho lần chạy sau

1. Giữ cấu hình S-01 làm đối chứng và lưu thông số đã áp dụng theo từng lần chạy. Thử mưa 42 và 70, độ ướt 45 và 80, góc mặt trời −8° và −15°. Chụp cùng vị trí ngoài trời khi đèn pha bật, kèm cặp ảnh ở mép hầm. Đánh giá riêng khả năng nhìn thấy mưa, vũng nước và tương phản của người.
2. Giữ vị trí camera trước 1,5 m, cao 1,6 m, pitch −5°, FOV 90° và 960 × 540 px cho đối chứng. Đổi khoảng cách bus–camera thành 10, 15 và 20 m, góc bus so với đường thành 45°, 65° và 90°. Kiểm tra bánh nằm trên mặt đường, chừa khoảng hở với trụ và tường. Lấy ở ít nhất ba đoạn đường có hình học khác nhau và thử thêm seed 1730, 1731.
3. Đồng bộ chụp theo tiến độ người đi bộ với các pha chưa thấy, lộ 25–50%, lộ trên 75% và lộ trọn người. Luân phiên hướng băng, vóc dáng và trang phục. Bố trí xe con có quỹ đạo để một phần tập chứa 2–3 ô tô nhìn rõ. Kiểm tra số đối tượng thật trong camera sau khi sinh và lưu các mask nhỏ trong dữ liệu gốc để có thể phân tích riêng.
