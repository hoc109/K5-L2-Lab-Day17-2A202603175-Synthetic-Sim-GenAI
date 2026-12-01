# Ảnh sinh bằng AI

Dùng **OpenAI ImageGen tích hợp trong Codex** để sinh từng khung dashcam. 20 khung được chọn là PNG 1672 × 941 px, bố cục ngang 16:9, góc nhìn từ camera trước của ô tô. Kết quả sinh ảnh không kèm mã phiên bản model hay seed.

## Ảnh sinh, ảnh giữ và số box

| Nhóm | Kịch bản | Sinh được | Giữ | Loại | `person` | `car` | `bus` |
|---|---|---:|---:|---:|---:|---:|---:|
| G1 | Trẻ xuất hiện từ sau xe buýt đang đỗ | 5 | 4 | 1 | 8 | 12 | 4 |
| G2 | Đêm mưa và người băng qua đường | 4 | 4 | 0 | 25 | 8 | 2 |
| G3 | Ngõ hẹp ban ngày có người và xe đỗ | 4 | 4 | 0 | 20 | 12 | 0 |
| G4 | Sương mù hoặc ngược sáng | 4 | 4 | 0 | 8 | 10 | 4 |
| G5 | Giao thông đông giờ tan tầm | 4 | 4 | 0 | 65 | 19 | 7 |
| **Tổng** | | **21** | **20** | **1** | **126** | **61** | **17** |

Tổng cộng 22 yêu cầu sinh ảnh, trong đó một yêu cầu G1 không trả ảnh. Trong 21 ảnh nhận được, loại một ảnh G1 vì trẻ và người lớn đã đi cạnh xe buýt, tách hẳn khỏi biên xe. Ảnh thay thế giữ phần đầu, balô và chân trẻ còn thấy ở mép xe buýt. [Ảnh G1 được chọn thay thế](../ai_images/g1_02.png)

Dùng YOLO26n để đề xuất box rồi đối chiếu từng khung với ảnh gốc và chỉnh bằng mắt. Gán người nhìn thấy ngoài xe kín, gồm người đi bộ, người ở vỉa và người trên xe hai bánh. Xe van và xe tải thuộc `car`, xe buýt và xe khách thuộc `bus`. Box bao phần vật thể nhìn thấy. Bỏ qua vật có một cạnh dưới 20 px, xe hai bánh, phản xạ trên đường, nắp ca-pô của xe gắn camera và các đốm sáng chưa rõ vật thể. Dùng `occluded` cho phần bị vật khác che và `truncated` cho phần vượt biên ảnh.

XML có **204 box**, gồm 126 box đánh dấu bị che và 14 box đánh dấu cắt biên. Đã kiểm tra tên ảnh, kích thước, lớp và tọa độ qua trình gán nhãn của bài. [boxes.xml](../ai_images/boxes.xml)

## Nhận xét khi rà ảnh

- **G1** có cả pha trẻ vừa ló một phần và pha trẻ đã bước ra ở lối qua đường. Cảnh đặt trẻ cạnh người lớn, xe buýt đỗ sát lề. Cần kiểm tra biên áo, cột biển và cửa xe để tránh gộp người với vật chắn. [G1 vừa ló](../ai_images/g1_02.png) · [G1 đang bước qua](../ai_images/g1_04.png)
- **G2** thể hiện vệt mưa, giọt nước và phản xạ trên mặt nhựa rõ hơn lô CARLA. Khi đèn hắt mạnh, phần phản sáng có thể kéo dài qua nhiều vạch đường. Box kết thúc ở lốp xe hoặc chân người. Ảnh chợ ban đêm có nhiều người chỉ thấy đầu hoặc thân trên sau sạp. [G2 đường mưa](../ai_images/g2_01.png) · [G2 giao lộ chợ](../ai_images/g2_04.png)
- **G3** bổ sung nhà ống, ngõ hẹp, xe đỗ nối đuôi và người đi hai chiều. Có ca người đi bộ bị van che và ca ô tô bị người che ở cuối ngõ. Các tay lái xe máy ở xa dễ bị model gộp với xe. [G3 van che người](../ai_images/g3_02.png) · [G3 ngõ có xe đỗ](../ai_images/g3_03.png)
- **G4** gồm hai ảnh sương mù và hai ảnh ngược sáng. Ở ảnh sương dày, đôi đèn xa thiếu đường viền để nhận diện chắc chắn nên không gán box. Hướng xe buýt xanh ở làn bên kia vạch vàng cũng kém rõ. Ảnh ngược nắng giữ được bóng người cạnh nhà chờ và dáng xe dưới vùng lóe sáng. [G4 sương dày](../ai_images/g4_01.png) · [G4 ngược sáng](../ai_images/g4_04.png)
- **G5** bổ sung cảnh xe buýt, ô tô, người băng qua và người trên xe máy cùng xuất hiện. Các vai, mũ bảo hiểm và xe gần nhau dễ làm box tự động gộp hai người hoặc khoanh cả xe máy. Ví dụ, hai người đội mũ trắng trên cùng một xe trước trạm được gán box riêng theo phần còn thấy. [G5 giao lộ](../ai_images/g5_02.png) · [G5 trạm xe buýt](../ai_images/g5_03.png)

## So với lô CARLA

Ảnh AI mở rộng bối cảnh Việt Nam và độ đa dạng về mật độ, thời tiết và góc nhìn. G1 có ca người bị thân xe buýt che, G2 cho thấy mưa đang rơi rõ hơn, còn G5 có nhiều chủ thể cùng nằm trong góc nhìn. Khung CARLA nhất quán về kích thước và cung cấp mask theo đối tượng để đối chiếu box, độ che khuất và pixel nhìn thấy. Ảnh AI cần ước lượng đường biên bằng mắt. Vật ở xa, hình phản chiếu, chữ trên biển và hướng di chuyển dễ thiếu nhất quán. Cảnh đông và vùng sáng lóa cần rà kỹ hơn, nhất là khi hình dáng người và xe dính nhau. [Báo cáo CARLA](carla_review.md)

## Prompt đã dùng

Mỗi yêu cầu dùng phần chung dưới đây, một dòng trống rồi đến phần kịch bản theo tên ảnh.

```text
Generate one photorealistic 16:9 landscape frame from a forward-facing car dashcam mounted roughly 1.6 m above the road, with a natural wide lens and ordinary dashcam exposure. A contemporary Vietnamese street, right-hand traffic, plausible human and vehicle proportions, clear visible contours for object detection. Single uncropped frame, no camera interface, collage, annotations, caption, or watermark.
```

### G1 · Trẻ xuất hiện từ sau xe buýt đang đỗ

- **g1_01.png** — A calm road-safety scene outside a Hanoi elementary school in overcast morning light, seen from a stationary dashcam at a well-marked crossing. A schoolchild with a blue schoolbag and an adult holding the child's hand have just come into view from behind the rear corner of a green city bus parked at the curb. Their feet are on the raised sidewalk crossing entrance. The bus still partly blocks the adult from view. Traffic is at a standstill and spacious. Ordinary Vietnamese tube houses, realistic pedestrian posture.
- **g1_02.png** — A quiet Hanoi residential street in ordinary soft daylight before school pickup. Stationary car dashcam 12 to 16 meters from the rear of a stopped cream school shuttle parked close to the right curb. The main subject is a schoolchild with a backpack just becoming visible around the shuttle's corner, halfway hidden by the solid rear edge of the shuttle in the dashcam view, with only the visible side of the head, shoulder, backpack and one leg emerging on the sidewalk. An accompanying adult is fully visible farther along the protected elevated sidewalk and looking toward the child. All cars are parked. Keep the two bodies distinct, show the full street context, and make the bus edge's partial occlusion visually unmistakable.
- **g1_03.png** — A Da Nang residential block with concrete row houses and palms, soft late-afternoon light, seen from a parked car's dashcam. A child walking with a guardian becomes visible at the near end of a stopped dark green transit bus, in front of a protected pedestrian island. The child is just clearing the bus outline, one lower leg naturally still occluded. A white car is parked farther down the road.
- **g1_04.png** — A Vietnamese neighborhood intersection in dry morning sunlight, camera inside a stationary car at a crossing. A yellow-and-white local bus is parked in oblique profile. A school-age child with a backpack and an adult have just stepped clear of the bus's rear corner at the entrance to a raised pedestrian crossing. Nearby vehicles are fully stopped and separated from the crossing. A gray car is parked on the opposite curb.

### G2 · Đêm mưa và người băng qua đường

- **g2_01.png** — Hanoi at night during heavy rain. Looking along a two-lane street toward a zebra crossing, one adult in a bright raincoat is halfway across. Distinct rain streaks in the beams, reflections of amber shop lights on wet black asphalt, a sedan slowing and a city bus farther back. Keep the pedestrian silhouette and separate vehicles readable.
- **g2_02.png** — Ho Chi Minh City at night, a straight neighborhood street during a downpour. A pedestrian in a blue poncho crosses from right to left in front of a stopped taxi. A second vehicle is visible around the junction. Cold white headlights, broken ripples in the road puddles and a few out-of-focus droplets on the edge of the windshield.
- **g2_03.png** — Hue riverside city street after dark, heavy rain still falling. Two distinct adults cross the wet road near the streetlights, one wearing a red poncho and another in a dark coat. A slow city bus with headlights on and a compact car leave a clear gap by the crossing. Streetlight reflections, rain spray, undistorted proportions.
- **g2_04.png** — Vietnamese market intersection at night in heavy rain with a single person in a pale rain jacket and holding an umbrella midway across the near lane. An oncoming silver car and a dark hatchback are individually visible. A working traffic signal, rain streaks illuminated by headlamps, wet zebra stripes and subdued dashcam exposure.

### G3 · Ngõ hẹp ban ngày có người và xe đỗ

- **g3_01.png** — Daytime in a narrow Hanoi alley lined with tall Vietnamese tube houses. Two different compact cars parked tight to the wall, and four clearly distinguishable people walking at different depths including one walking toward the dashcam. Cables overhead and simple storefronts, uneven everyday lighting, passable space between people and parked cars.
- **g3_02.png** — Daytime residential alley in Ho Chi Minh City with weathered gates, balconies and plants. A white van and a silver hatchback are parked along opposite edges, several pedestrians walk through the remaining space, with one adult partly hidden by the corner of the van. Distinct individual silhouettes, modest daylight.
- **g3_03.png** — Late-morning narrow Da Nang lane beside small shops and low balconies. A red hatchback and gray sedan parked nose-to-tail, three visible pedestrians walking both toward and away from the car. One ordinary parked scooter for context, authentic road perspective, separated readable silhouettes.
- **g3_04.png** — Shaded Vietnamese neighborhood alley in daytime, looking toward a bright bend between crowded row houses. Three parked automobiles in staggered positions, four pedestrians at different depths and with distinct poses, one person entering the alley from a side doorway. Clean vehicle geometry and plausible two-way foot traffic.

### G4 · Sương mù hoặc ngược sáng

- **g4_01.png** — Dense early-morning fog on a Vietnamese highland road with concrete shops. A blue local bus and a gray sedan ahead, and one person standing at the shoulder beside a utility pole. Progressive contrast loss into the fog and soft headlamp halo, keep the silhouettes of the three targets individually legible.
- **g4_02.png** — Low sunrise directly ahead on a Vietnamese suburban road, with backlight and a small lens flare near the sun. A person on the roadside appears in silhouette, a bus is seen from behind, and two cars approach from farther away. Road geometry remains visible and highlights are clipped only near the sun.
- **g4_03.png** — Gray fog on a Vietnamese road beside low tiled houses and vegetation. A white minibus emerges from fog in the opposing lane, a dark hatchback ahead in the dashcam lane, and a pedestrian on the verge at medium range. Strong depth-dependent haze but separately identifiable object contours.
- **g4_04.png** — Strong late-afternoon backlight on a Vietnamese city approach. A stopped city bus at the curb, a passenger vehicle in the neighboring lane, and two backlit pedestrians near the bus stop with distinct silhouettes. Ordinary dashcam dynamic range, local glare and long shadows, plausible road markings.

### G5 · Giao thông đông giờ tan tầm

- **g5_01.png** — Hanoi arterial at evening rush hour, street level traffic nearly stopped. A red and cream city bus, multiple distinct passenger cars, four to six clearly discernible pedestrians and motorcyclists near the curb, busy but each foreground person anatomically plausible. Small Vietnamese shopfronts and overhead wires.
- **g5_02.png** — Ho Chi Minh City rush hour at a broad signalized intersection at dusk. A city bus and a line of cars in mixed traffic. Several helmeted riders wait between lanes and pedestrians enter the zebra crossing, with distinct bodies and plausible scale, ordinary stop-and-go dashcam frame.
- **g5_03.png** — Vietnamese commute traffic by a Da Nang bus stop late on a weekday afternoon. A bus taking passengers, a queue of three or four cars and several people walking along the curb at varying distances, with two or three scooter riders in the moving lane. Realistic overlaps and visible individual silhouettes.
- **g5_04.png** — Early morning rush hour in front of a busy Vietnamese neighborhood market. A local bus and multiple cars near an intersection, several commuters on foot and on scooters share the frame. Vehicles keep believable gaps and each nearby pedestrian is individually recognizable, soft humid morning light.

### Hai yêu cầu G1 ngoài bộ ảnh giữ lại

- **Ảnh đã loại** — A quiet neighborhood in Ho Chi Minh City at midday, view from a stopped car. A short cream school shuttle bus is parked beside the pavement. A schoolchild with a small backpack and an adult emerge from behind the end of the shuttle onto the open sidewalk at a clearly marked crossing. Children and adults are at a safe distance from vehicles. One identifiable sedan is parked across the street.
- **Yêu cầu không trả ảnh** — Hanoi residential street, overcast morning, a city bus parked close to the right curb, seen from behind and slightly left. A school-age child with a small backpack is mid-step out from behind the bus's rear corner into the lane, with one side partly occluded by the bus. A passenger sedan is farther up the opposite lane. Modest tube houses and trees.
