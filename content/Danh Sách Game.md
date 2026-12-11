---
publish: true
created: 2026-09-27T10:58
modified: 2026-12-11T11:21
---


````tabsdown
tab: Level 1

```dataview 
TABLE without id
cover-img as "Ảnh Bìa",
link(file.link,title) as "Tên",
player as "Người Chơi",
duration +" phút" as "Thời Lượng",
tags as "Thể Loại"
FROM "Games"
WHERE level = 1
SORT title ASC
```

tab: Level 2

```dataview 
TABLE without id
cover-img as "Ảnh Bìa",
link(file.link,title) as "Tên",
player as "Người Chơi",
duration +" phút" as "Thời Lượng",
tags as "Thể Loại"
FROM "Games"
WHERE level = 2
SORT title ASC
```
tab: Level 3

>[!danger|ttl-c txt-c] Nhắc Nhở: Nhân viên hội quán sẽ không hướng dẫn game level 3

```dataview 
TABLE without id
cover-img as "Ảnh Bìa",
link(file.link,title) as "Tên",
player as "Người Chơi",
duration +" phút" as "Thời Lượng",
tags as "Thể Loại"
FROM "Games"
WHERE level = 3
SORT title ASC
```

````
---
> [!statblocks|left wfull txt-c]
>  📍 Địa chỉ: 116A Phạm Phú Thứ, phường Bình Tiên, tp. HCM
> ⏰ Hoạt Động: 10:00 - 22:00
> ☎️ Số Điện Thoại: 0773654204