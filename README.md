empty
-- 案例1：四項全勾、全部有值（基本情況）
-- 預期：(1)860 (2)臺北大安仁愛…淨額3100 (3)120 (4)定存單200萬元；合計4280
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 1, Item1_1_Des = '20261119|120',
    Item1_2_Flag = 1, Item1_2_Des = '20261119|860',
    Item1_3_Flag = 1, Item1_3_Des = '臺北|大安|仁愛|30|45|80|3600|500|3100',
    Item1_4_Flag = 1, Item1_4_Des = '定存單 200 萬元',
    Item2_Des = '4280|300'
WHERE OnlineSeqNo = ;

-- 案例2：只勾集保（確認 Item1_2 顯示在 (1)）
-- 預期：只顯示(1)500；合計500
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 0, Item1_1_Des = '',
    Item1_2_Flag = 1, Item1_2_Des = '20261201|500',
    Item1_3_Flag = 0, Item1_3_Des = '',
    Item1_4_Flag = 0, Item1_4_Des = '',
    Item2_Des = '500|150'
WHERE OnlineSeqNo = ;

-- 案例3：只勾不動產（9 段值各不相同，確認每段位置）
-- 預期：只顯示(2) 高雄市苓雅區成功段；土地12.5坪；建物38坪；每建坪42萬；合計1596萬；扣除200萬；淨額1396萬；合計2000
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 0, Item1_1_Des = '',
    Item1_2_Flag = 0, Item1_2_Des = '',
    Item1_3_Flag = 1, Item1_3_Des = '高雄|苓雅|成功|12.5|38|42|1596|200|1396',
    Item1_4_Flag = 0, Item1_4_Des = '',
    Item2_Des = '2000|500'
WHERE OnlineSeqNo = ;

-- 案例4：只勾銀行＋其他（確認 Item1_1→(3)、Item1_4→(4)）
-- 預期：只顯示(3)88、(4)保單價值準備金100萬元；合計188
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 1, Item1_1_Des = '20261130|88',
    Item1_2_Flag = 0, Item1_2_Des = '',
    Item1_3_Flag = 0, Item1_3_Des = '',
    Item1_4_Flag = 1, Item1_4_Des = '保單價值準備金 100 萬元',
    Item2_Des = '188|50'
WHERE OnlineSeqNo = ;

-- 案例5：全部 0、Des 全空
-- 預期：(1)~(4)全隱藏，只剩「財產總金額： 萬元」，金額空白
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 0, Item1_1_Des = '',
    Item1_2_Flag = 0, Item1_2_Des = '',
    Item1_3_Flag = 0, Item1_3_Des = '',
    Item1_4_Flag = 0, Item1_4_Des = '',
    Item2_Des = ''
WHERE OnlineSeqNo = ;

-- 案例6：全部 NULL（模擬舊資料）
-- 預期：Flag 全為 false、Des 各 key 為 ""、TotalWealth=null；報表同案例5
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = NULL, Item1_1_Des = NULL,
    Item1_2_Flag = NULL, Item1_2_Des = NULL,
    Item1_3_Flag = NULL, Item1_3_Des = NULL,
    Item1_4_Flag = NULL, Item1_4_Des = NULL,
    Item2_Des = NULL
WHERE OnlineSeqNo = ;

-- 案例7：Flag=0 但 Des 有值（確認只看 Flag）
-- 預期：(1)~(4)全隱藏；API 的 Des 仍有拆出值；合計999
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 0, Item1_1_Des = '20261101|50',
    Item1_2_Flag = 0, Item1_2_Des = '20261101|70',
    Item1_3_Flag = 0, Item1_3_Des = '桃園|中壢|新興|10|20|30|600|0|600',
    Item1_4_Flag = 0, Item1_4_Des = '不應顯示：其他財力',
    Item2_Des = '999|100'
WHERE OnlineSeqNo = ;

-- 案例8：Flag=1 但 Des 為 NULL 或空字串
-- 預期：(1)~(4)全顯示但數值空白（只有固定文字）；合計0
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 1, Item1_1_Des = NULL,
    Item1_2_Flag = 1, Item1_2_Des = '',
    Item1_3_Flag = 1, Item1_3_Des = NULL,
    Item1_4_Flag = 1, Item1_4_Des = '',
    Item2_Des = '0|0'
WHERE OnlineSeqNo = ;

-- 案例9：特殊內容（千分位、0、部分段空白、HTML 特殊字元、長文字、合計非數字）
-- 預期：(3)1,234.5（原值）(1)0 (2)段/土地坪/扣除額空白 (4)<b>等字元須原樣顯示不被解析、長文字換行正常；
--       合計 abc 非數字 → TotalWealth=null，顯示空白
-- Item1_4_Des 長度：109 字 / BIG5 180 bytes（上限 200）
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 1, Item1_1_Des = '20261119|1,234.5',
    Item1_2_Flag = 1, Item1_2_Des = '20261119|0',
    Item1_3_Flag = 1, Item1_3_Des = '新北|板橋|||25|60|1500||1500',
    Item1_4_Flag = 1, Item1_4_Des = '<b>A&B</b> "測試" 客戶另提供壽險保單價值準備金約150萬元、外幣定存USD 20,000元(約64萬元)、黃金存摺約30萬元及未上市股票1,000股，以上皆附證明文件影本，請審核人員確認是否列入財力計算。',
    Item2_Des = 'abc|300'
WHERE OnlineSeqNo = ;

-- 案例10：格式不完整（段數不足、沒有 |）—— 規格未定義，觀察實際行為
-- 觀察：(3)無金額、(1)無日期但金額860、(2)只有市/區其餘段、合計980但擬給予額度缺段
UPDATE PC_CreditInfoBySales SET
    Item1_1_Flag = 1, Item1_1_Des = '20261119',
    Item1_2_Flag = 1, Item1_2_Des = '|860',
    Item1_3_Flag = 1, Item1_3_Des = '臺中|西屯',
    Item1_4_Flag = 0, Item1_4_Des = '',
    Item2_Des = '980'
WHERE OnlineSeqNo = ;
