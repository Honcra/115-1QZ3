# 第3次練習題目-隨堂-QZ3
>
>學號：113111139
><br />
>姓名：陳民輝
><br />
>作業撰寫時間：60 (mins，包含程式撰寫時間)
><br />
>最後撰寫文件日期：2026/12/07
>

本份文件包含以下主題：(至少需下面兩項，若是有多者可以自行新增)
- [x] 說明內容
- [x] 其他 (可以包含心得或是想跟老師反映)

## 說明內容

1. 請自行於自己的Unity專案中實作，並說明第11章(Topic11)中，「11.1至11.5」節中，主要處理遇到敵人，兔子要扣1血。今天除了敵人外，又有補包，其設定跟敵人一樣，唯一不同為加一血。請問程式應該要怎麼實作。

Ans:

### 實作想法
1. **第 11 章（11.1 至 11.5）原本遇到敵人扣 1 血的原理**：
   在 `PlayerHealth3D.cs` 中，兔子透過 `OnTriggerEnter(Collider collision)` 偵測碰到的物件。當碰到的物件 Tag 為 `"Enemy"` 時，執行 `health = health - 1;` 扣 1 點血量，並透過 `Debug.Log` 印出剩餘血量；若血量小於等於 0，則輸出「遊戲結束！」。
2. **新增補包（加 1 血）的設定與做法**：
   補包物件在 Unity 場景中的設定與敵人相同（掛載 Collider 並勾選 `Is Trigger`），唯一的差別是將補包的 Tag 設為 `"Heal"` 來區分。接著在 `PlayerHealth3D.cs` 的 `OnTriggerEnter` 方法中，新增判斷 `collision.gameObject.tag == "Heal"`，當兔子碰到補包時執行 `health = health + 1;` 回復 1 點血量，並印出目前剩餘血量。

### 程式碼實作（檔案：`PlayerHealth3D.cs`）
```csharp
private void OnTriggerEnter(Collider collision)
{
    // 新增：敵人碰撞
    if (collision.gameObject.tag == "Enemy")
    {
        Debug.Log("被敵人擊中！");
        health = health - 1; // 扣 1 血
        Debug.Log("剩餘血量：" + health);
        if (health <= 0)
        {
            Debug.Log("遊戲結束！");
            // 暫時這樣，下一章會改進
        }
    }
    if (collision.gameObject.tag == "Heal")
    {
        Debug.Log("被補包擊中！");
        health = health + 1; // 回 1 血
        Debug.Log("剩餘血量：" + health);
    }
}
```

## 其他
本次隨堂練習我在做的途中遭遇了許多困難多虧了老師的協助我才得以完成。