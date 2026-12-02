
# 通达信公式——技术指标公式、条件选股公式、专家系统公式、五彩K线公式

## docs
updated:20261203

https://blog.stockso.com/blog/tdx-part4/

## 说明

公式为通达信系统的缺省公式，各种通达信客户端的公式管理器中都可以看到。

## 技术指标公式
~~~
[
    {
        "序号": 1,
        "acCode": "MA",
        "acName": "均线",
        "isSys": 1
    },
    {
        "序号": 2,
        "acCode": "MA2",
        "acName": "均线",
        "isSys": 1
    },
    {
        "序号": 3,
        "acCode": "ABI",
        "acName": "绝对广量指标",
        "isSys": 1
    },
    {
        "序号": 4,
        "acCode": "ADL",
        "acName": "腾落指标",
        "isSys": 1
    },
    {
        "序号": 5,
        "acCode": "ADR",
        "acName": "涨跌比率",
        "isSys": 1
    },
    {
        "序号": 6,
        "acCode": "ARMS",
        "acName": "阿姆氏指标",
        "isSys": 1
    },
    {
        "序号": 7,
        "acCode": "BTI",
        "acName": "广量冲力指标",
        "isSys": 1
    },
    {
        "序号": 8,
        "acCode": "MCL",
        "acName": "麦克连指标",
        "isSys": 1
    },
    {
        "序号": 9,
        "acCode": "MSI",
        "acName": "麦氏综合指标",
        "isSys": 1
    },
    {
        "序号": 10,
        "acCode": "OBOS",
        "acName": "超买超卖指标",
        "isSys": 1
    },
    {
        "序号": 11,
        "acCode": "STIX",
        "acName": "指数平滑广量",
        "isSys": 1
    },
    {
        "序号": 12,
        "acCode": "CCI",
        "acName": "商品路径指标",
        "isSys": 1
    },
    {
        "序号": 13,
        "acCode": "KDJ",
        "acName": "随机指标",
        "isSys": 1
    },
    {
        "序号": 14,
        "acCode": "KDJ-TDX",
        "acName": "随机指标-传统版",
        "isSys": 1
    },
    {
        "序号": 15,
        "acCode": "MFI",
        "acName": "资金流量指标",
        "isSys": 1
    },
    {
        "序号": 16,
        "acCode": "MTM",
        "acName": "动量线",
        "isSys": 1
    },
    {
        "序号": 17,
        "acCode": "OSC",
        "acName": "变动速率线",
        "isSys": 1
    },
    {
        "序号": 18,
        "acCode": "ROC",
        "acName": "变动率指标",
        "isSys": 1
    },
    {
        "序号": 19,
        "acCode": "RSI",
        "acName": "相对强弱指标",
        "isSys": 1
    },
    {
        "序号": 20,
        "acCode": "KD",
        "acName": "随机指标KD",
        "isSys": 1
    },
    {
        "序号": 21,
        "acCode": "SKDJ",
        "acName": "慢速随机指标",
        "isSys": 1
    },
    {
        "序号": 22,
        "acCode": "UDL",
        "acName": "引力线",
        "isSys": 1
    },
    {
        "序号": 23,
        "acCode": "WR",
        "acName": "威廉指标",
        "isSys": 1
    },
    {
        "序号": 24,
        "acCode": "LWR",
        "acName": "LWR威廉指标",
        "isSys": 1
    },
    {
        "序号": 25,
        "acCode": "MARSI",
        "acName": "相对强弱平均线",
        "isSys": 1
    },
    {
        "序号": 26,
        "acCode": "BIAS-QL",
        "acName": "乖离率-传统版",
        "isSys": 1
    },
    {
        "序号": 27,
        "acCode": "BIAS",
        "acName": "乖离率",
        "isSys": 1
    },
    {
        "序号": 28,
        "acCode": "BIAS36",
        "acName": "三六乖离",
        "isSys": 1
    },
    {
        "序号": 29,
        "acCode": "BB",
        "acName": "布林极限",
        "isSys": 1
    },
    {
        "序号": 30,
        "acCode": "WIDTH",
        "acName": "布林极限宽",
        "isSys": 1
    },
    {
        "序号": 31,
        "acCode": "ASI",
        "acName": "振动升降指标",
        "isSys": 1
    },
    {
        "序号": 32,
        "acCode": "CHO",
        "acName": "佳庆指标",
        "isSys": 1
    },
    {
        "序号": 33,
        "acCode": "DMA",
        "acName": "平均差",
        "isSys": 1
    },
    {
        "序号": 34,
        "acCode": "DMI",
        "acName": "趋向指标",
        "isSys": 1
    },
    {
        "序号": 35,
        "acCode": "DPO",
        "acName": "区间震荡线",
        "isSys": 1
    },
    {
        "序号": 36,
        "acCode": "EMV",
        "acName": "简易波动指标",
        "isSys": 1
    },
    {
        "序号": 37,
        "acCode": "MACD",
        "acName": "平滑异同平均线",
        "isSys": 1
    },
    {
        "序号": 38,
        "acCode": "VMACD",
        "acName": "量平滑异同平均线",
        "isSys": 1
    },
    {
        "序号": 39,
        "acCode": "SMACD",
        "acName": "单线平滑异同平均线",
        "isSys": 1
    },
    {
        "序号": 40,
        "acCode": "QACD",
        "acName": "快速异同平均线",
        "isSys": 1
    },
    {
        "序号": 41,
        "acCode": "TRIX",
        "acName": "三重指数平均线",
        "isSys": 1
    },
    {
        "序号": 42,
        "acCode": "UOS",
        "acName": "终极指标",
        "isSys": 1
    },
    {
        "序号": 43,
        "acCode": "VPT",
        "acName": "量价曲线",
        "isSys": 1
    },
    {
        "序号": 44,
        "acCode": "WVAD",
        "acName": "威廉变异离散量",
        "isSys": 1
    },
    {
        "序号": 45,
        "acCode": "BRAR",
        "acName": "情绪指标",
        "isSys": 1
    },
    {
        "序号": 46,
        "acCode": "CR",
        "acName": "带状能量线",
        "isSys": 1
    },
    {
        "序号": 47,
        "acCode": "MASS",
        "acName": "梅斯线",
        "isSys": 1
    },
    {
        "序号": 48,
        "acCode": "PSY",
        "acName": "心理线",
        "isSys": 1
    },
    {
        "序号": 49,
        "acCode": "VR",
        "acName": "成交量变异率",
        "isSys": 1
    },
    {
        "序号": 50,
        "acCode": "WAD",
        "acName": "威廉多空力度线",
        "isSys": 1
    },
    {
        "序号": 51,
        "acCode": "AMO",
        "acName": "成交金额",
        "isSys": 1
    },
    {
        "序号": 52,
        "acCode": "OBV",
        "acName": "累积能量线",
        "isSys": 1
    },
    {
        "序号": 53,
        "acCode": "VOL",
        "acName": "成交量",
        "isSys": 1
    },
    {
        "序号": 54,
        "acCode": "VOL-TDX",
        "acName": "成交量(虚拟)",
        "isSys": 1
    },
    {
        "序号": 55,
        "acCode": "AMO-TDX",
        "acName": "成交金额(虚拟)",
        "isSys": 1
    },
    {
        "序号": 56,
        "acCode": "SHORTVOL",
        "acName": "抛空量(适用于港股)",
        "isSys": 1
    },
    {
        "序号": 57,
        "acCode": "CCL",
        "acName": "持仓量(适用于期货)",
        "isSys": 1
    },
    {
        "序号": 58,
        "acCode": "CCYD",
        "acName": "持仓异动(适用于期货)",
        "isSys": 1
    },
    {
        "序号": 59,
        "acCode": "VRSI",
        "acName": "相对强弱量",
        "isSys": 1
    },
    {
        "序号": 60,
        "acCode": "ACD",
        "acName": "升降线",
        "isSys": 1
    },
    {
        "序号": 61,
        "acCode": "BBI",
        "acName": "多空均线",
        "isSys": 1
    },
    {
        "序号": 62,
        "acCode": "EXPMA",
        "acName": "指数平均线",
        "isSys": 1
    },
    {
        "序号": 63,
        "acCode": "EXPMA_S",
        "acName": "指数平均线-副图",
        "isSys": 1
    },
    {
        "序号": 64,
        "acCode": "HMA",
        "acName": "高价平均线",
        "isSys": 1
    },
    {
        "序号": 65,
        "acCode": "LMA",
        "acName": "低价平均线",
        "isSys": 1
    },
    {
        "序号": 66,
        "acCode": "VMA",
        "acName": "变异平均线",
        "isSys": 1
    },
    {
        "序号": 67,
        "acCode": "PCNT",
        "acName": "幅度比",
        "isSys": 1
    },
    {
        "序号": 68,
        "acCode": "BOLL-M",
        "acName": "布林线-传统版",
        "isSys": 1
    },
    {
        "序号": 69,
        "acCode": "BOLL-RB",
        "acName": "布林彩虹",
        "isSys": 1
    },
    {
        "序号": 70,
        "acCode": "BOLL",
        "acName": "布林线",
        "isSys": 1
    },
    {
        "序号": 71,
        "acCode": "XT",
        "acName": "箱体",
        "isSys": 1
    },
    {
        "序号": 72,
        "acCode": "SQJZ",
        "acName": "神奇九转",
        "isSys": 1
    },
    {
        "序号": 73,
        "acCode": "NXX",
        "acName": "牛熊线",
        "isSys": 1
    },
    {
        "序号": 74,
        "acCode": "JAX",
        "acName": "济安线",
        "isSys": 1
    },
    {
        "序号": 75,
        "acCode": "PBX",
        "acName": "瀑布线",
        "isSys": 1
    },
    {
        "序号": 76,
        "acCode": "ENE",
        "acName": "轨道线",
        "isSys": 1
    },
    {
        "序号": 77,
        "acCode": "MIKE",
        "acName": "麦克支撑压力",
        "isSys": 1
    },
    {
        "序号": 78,
        "acCode": "SAR",
        "acName": "抛物线指标",
        "isSys": 1
    },
    {
        "序号": 79,
        "acCode": "TDXWAVE",
        "acName": "通达信趋势浪",
        "isSys": 1
    },
    {
        "序号": 80,
        "acCode": "VTY",
        "acName": "价格变异率",
        "isSys": 1
    },
    {
        "序号": 81,
        "acCode": "ZXNH",
        "acName": "直线拟合",
        "isSys": 1
    },
    {
        "序号": 82,
        "acCode": "ZX",
        "acName": "重心线",
        "isSys": 1
    },
    {
        "序号": 83,
        "acCode": "AMV",
        "acName": "成本价均线",
        "isSys": 1
    },
    {
        "序号": 84,
        "acCode": "PAV",
        "acName": "筹码引力",
        "isSys": 1
    },
    {
        "序号": 85,
        "acCode": "PAVE",
        "acName": "强筹码引力",
        "isSys": 1
    },
    {
        "序号": 86,
        "acCode": "MCST",
        "acName": "市场成本",
        "isSys": 1
    },
    {
        "序号": 87,
        "acCode": "NVI",
        "acName": "负成交量",
        "isSys": 1
    },
    {
        "序号": 88,
        "acCode": "PVI",
        "acName": "正成交量",
        "isSys": 1
    },
    {
        "序号": 89,
        "acCode": "SSRP",
        "acName": "筹码峰",
        "isSys": 1
    },
    {
        "序号": 90,
        "acCode": "HSL",
        "acName": "换手线",
        "isSys": 1
    },
    {
        "序号": 91,
        "acCode": "HSCOL",
        "acName": "换手柱",
        "isSys": 1
    },
    {
        "序号": 92,
        "acCode": "DBQR",
        "acName": "对比强弱(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 93,
        "acCode": "DBQRV",
        "acName": "对比强弱量(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 94,
        "acCode": "JS",
        "acName": "加速线",
        "isSys": 1
    },
    {
        "序号": 95,
        "acCode": "DBLB",
        "acName": "对比量比(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 96,
        "acCode": "SCAMO",
        "acName": "市场总额(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 97,
        "acCode": "WSBVOL",
        "acName": "维斯波成交量",
        "isSys": 1
    },
    {
        "序号": 98,
        "acCode": "BBIBOLL",
        "acName": "多空布林线",
        "isSys": 1
    },
    {
        "序号": 99,
        "acCode": "ALLIGAT",
        "acName": "鳄鱼线",
        "isSys": 1
    },
    {
        "序号": 100,
        "acCode": "GMMA",
        "acName": "顾比均线",
        "isSys": 1
    },
    {
        "序号": 101,
        "acCode": "ACCER",
        "acName": "幅度涨速",
        "isSys": 1
    },
    {
        "序号": 102,
        "acCode": "CYD",
        "acName": "承接因子",
        "isSys": 1
    },
    {
        "序号": 103,
        "acCode": "CYE",
        "acName": "市场趋势",
        "isSys": 1
    },
    {
        "序号": 104,
        "acCode": "CYR",
        "acName": "市场强弱",
        "isSys": 1
    },
    {
        "序号": 105,
        "acCode": "CYF",
        "acName": "市场能量",
        "isSys": 1
    },
    {
        "序号": 106,
        "acCode": "FSL",
        "acName": "分水岭",
        "isSys": 1
    },
    {
        "序号": 107,
        "acCode": "ADTM",
        "acName": "动态买卖气指标",
        "isSys": 1
    },
    {
        "序号": 108,
        "acCode": "ATR",
        "acName": "真实波幅",
        "isSys": 1
    },
    {
        "序号": 109,
        "acCode": "DKX",
        "acName": "多空线",
        "isSys": 1
    },
    {
        "序号": 110,
        "acCode": "TAPI",
        "acName": "指数点成交值(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 111,
        "acCode": "XS",
        "acName": "薛斯通道",
        "isSys": 1
    },
    {
        "序号": 112,
        "acCode": "XS2",
        "acName": "薛斯通道II",
        "isSys": 1
    },
    {
        "序号": 113,
        "acCode": "唐奇安",
        "acName": "唐奇安通道",
        "isSys": 1
    },
    {
        "序号": 114,
        "acCode": "QR",
        "acName": "强弱指标(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 115,
        "acCode": "GDX",
        "acName": "轨道线",
        "isSys": 1
    },
    {
        "序号": 116,
        "acCode": "JLHB",
        "acName": "绝路航标",
        "isSys": 1
    },
    {
        "序号": 117,
        "acCode": "MA交易",
        "acName": "MA交易",
        "isSys": 1
    },
    {
        "序号": 118,
        "acCode": "MACD交易",
        "acName": "MACD交易",
        "isSys": 1
    },
    {
        "序号": 119,
        "acCode": "KDJ交易",
        "acName": "KDJ交易",
        "isSys": 1
    },
    {
        "序号": 120,
        "acCode": "肯特纳",
        "acName": "肯特纳通道交易",
        "isSys": 1
    },
    {
        "序号": 121,
        "acCode": "日内突破",
        "acName": "日内突破交易",
        "isSys": 1
    },
    {
        "序号": 122,
        "acCode": "HANS123",
        "acName": "日内HANS交易",
        "isSys": 1
    },
    {
        "序号": 123,
        "acCode": "SG-XDT",
        "acName": "心电图(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 124,
        "acCode": "SG-NDB",
        "acName": "脑电波(神系)",
        "isSys": 1
    },
    {
        "序号": 125,
        "acCode": "SG-SMX",
        "acName": "生命线(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 126,
        "acCode": "SG-LB",
        "acName": "量比(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 127,
        "acCode": "SG-PF",
        "acName": "强势股评分(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 128,
        "acCode": "CYC",
        "acName": "成本均线",
        "isSys": 1
    },
    {
        "序号": 129,
        "acCode": "CYS",
        "acName": "市场盈亏",
        "isSys": 1
    },
    {
        "序号": 130,
        "acCode": "CYQKL",
        "acName": "博弈K线长度",
        "isSys": 1
    },
    {
        "序号": 131,
        "acCode": "CYW",
        "acName": "主力控盘",
        "isSys": 1
    },
    {
        "序号": 132,
        "acCode": "RAD",
        "acName": "威力雷达(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 133,
        "acCode": "LON",
        "acName": "龙系长线",
        "isSys": 1
    },
    {
        "序号": 134,
        "acCode": "SHT",
        "acName": "龙系短线",
        "isSys": 1
    },
    {
        "序号": 135,
        "acCode": "ZLJC",
        "acName": "主力进出",
        "isSys": 1
    },
    {
        "序号": 136,
        "acCode": "ZLMM",
        "acName": "主力买卖",
        "isSys": 1
    },
    {
        "序号": 137,
        "acCode": "SLZT",
        "acName": "神龙在天",
        "isSys": 1
    },
    {
        "序号": 138,
        "acCode": "ADVOL",
        "acName": "龙系离散量",
        "isSys": 1
    },
    {
        "序号": 139,
        "acCode": "CJDX",
        "acName": "超级短线",
        "isSys": 1
    },
    {
        "序号": 140,
        "acCode": "ZJTJ",
        "acName": "庄家抬轿",
        "isSys": 1
    },
    {
        "序号": 141,
        "acCode": "ZBCD",
        "acName": "准备抄底",
        "isSys": 1
    },
    {
        "序号": 142,
        "acCode": "BDZX",
        "acName": "波段之星",
        "isSys": 1
    },
    {
        "序号": 143,
        "acCode": "LHXJ",
        "acName": "猎狐先觉",
        "isSys": 1
    },
    {
        "序号": 144,
        "acCode": "LYJH",
        "acName": "猎鹰歼狐",
        "isSys": 1
    },
    {
        "序号": 145,
        "acCode": "JFZX",
        "acName": "飓风智能中线",
        "isSys": 1
    },
    {
        "序号": 146,
        "acCode": "CYHT",
        "acName": "财运亨通",
        "isSys": 1
    },
    {
        "序号": 147,
        "acCode": "SCR",
        "acName": "筹码集中度",
        "isSys": 1
    },
    {
        "序号": 148,
        "acCode": "ASR",
        "acName": "浮筹比例",
        "isSys": 1
    },
    {
        "序号": 149,
        "acCode": "BSQJ",
        "acName": "买卖区间",
        "isSys": 1
    },
    {
        "序号": 150,
        "acCode": "ZJL",
        "acName": "折价率,用于排序",
        "isSys": 1
    },
    {
        "序号": 151,
        "acCode": "CDP-STD",
        "acName": "逆势操作",
        "isSys": 1
    },
    {
        "序号": 152,
        "acCode": "TBP-STD",
        "acName": "趋势平衡点",
        "isSys": 1
    },
    {
        "序号": 153,
        "acCode": "SC",
        "acName": "三叉",
        "isSys": 1
    },
    {
        "序号": 154,
        "acCode": "NDB",
        "acName": "脑电波",
        "isSys": 1
    },
    {
        "序号": 155,
        "acCode": "JYJL",
        "acName": "交易参考均量",
        "isSys": 1
    },
    {
        "序号": 156,
        "acCode": "JSJG",
        "acName": "参考结算价(适用于金融期货)",
        "isSys": 1
    },
    {
        "序号": 157,
        "acCode": "PRICEV",
        "acName": "价格波动率",
        "isSys": 1
    },
    {
        "序号": 158,
        "acCode": "HISV",
        "acName": "历史波动率",
        "isSys": 1
    },
    {
        "序号": 159,
        "acCode": "VOLATILITY",
        "acName": "期权波动率",
        "isSys": 1
    },
    {
        "序号": 160,
        "acCode": "ICHIMOKU",
        "acName": "一目均衡图",
        "isSys": 1
    },
    {
        "序号": 161,
        "acCode": "CPBS",
        "acName": "操盘BS点",
        "isSys": 1
    },
    {
        "序号": 162,
        "acCode": "QSDK",
        "acName": "趋势DK点",
        "isSys": 1
    },
    {
        "序号": 163,
        "acCode": "CYX",
        "acName": "撑压线",
        "isSys": 1
    },
    {
        "序号": 164,
        "acCode": "WAVE",
        "acName": "波浪分析",
        "isSys": 1
    },
    {
        "序号": 165,
        "acCode": "SKSD",
        "acName": "时空隧道",
        "isSys": 1
    },
    {
        "序号": 166,
        "acCode": "短线决策",
        "acName": "短线持股持币区",
        "isSys": 1
    },
    {
        "序号": 167,
        "acCode": "中线决策",
        "acName": "中线持股持币区",
        "isSys": 1
    },
    {
        "序号": 168,
        "acCode": "红绿波段",
        "acName": "红绿波段(适用于券商)",
        "isSys": 1
    },
    {
        "序号": 169,
        "acCode": "撑压信号",
        "acName": "撑压信号(适用于券商)",
        "isSys": 1
    },
    {
        "序号": 170,
        "acCode": "XLPL",
        "acName": "吸拉派落",
        "isSys": 1
    },
    {
        "序号": 171,
        "acCode": "GSTQ",
        "acName": "股市天气",
        "isSys": 1
    },
    {
        "序号": 172,
        "acCode": "AROON",
        "acName": "阿隆指标",
        "isSys": 1
    },
    {
        "序号": 173,
        "acCode": "CFJT",
        "acName": "财富阶梯",
        "isSys": 1
    },
    {
        "序号": 174,
        "acCode": "TJCJL",
        "acName": "太极成交量",
        "isSys": 1
    },
    {
        "序号": 175,
        "acCode": "RGBAND",
        "acName": "红绿带状线",
        "isSys": 1
    },
    {
        "序号": 176,
        "acCode": "ZJFZ",
        "acName": "追击反转",
        "isSys": 1
    },
    {
        "序号": 177,
        "acCode": "LIFELINE",
        "acName": "中期生命线",
        "isSys": 1
    },
    {
        "序号": 178,
        "acCode": "紫峰能量",
        "acName": "",
        "isSys": 1
    },
    {
        "序号": 179,
        "acCode": "神奇色阶",
        "acName": "",
        "isSys": 1
    },
    {
        "序号": 180,
        "acCode": "ZSDB",
        "acName": "指数对比(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 181,
        "acCode": "HYDB",
        "acName": "行业对比(需下载日线)",
        "isSys": 1
    },
    {
        "序号": 182,
        "acCode": "DKCOL",
        "acName": "多空能量柱(适用于分时主图)",
        "isSys": 1
    },
    {
        "序号": 183,
        "acCode": "FSCAGE",
        "acName": "分时笼子(适用于分时主图)",
        "isSys": 1
    },
    {
        "序号": 184,
        "acCode": "FKX",
        "acName": "反K线",
        "isSys": 1
    },
    {
        "序号": 185,
        "acCode": "NXTS",
        "acName": "牛熊天数",
        "isSys": 1
    },
    {
        "序号": 186,
        "acCode": "ZJLX",
        "acName": "资金流向",
        "isSys": 1
    },
    {
        "序号": 187,
        "acCode": "ZJQDL",
        "acName": "资金主买",
        "isSys": 1
    },
    {
        "序号": 188,
        "acCode": "ZJBY",
        "acName": "资金搏弈",
        "isSys": 1
    },
    {
        "序号": 189,
        "acCode": "DDX",
        "acName": "大单动向",
        "isSys": 1
    },
    {
        "序号": 190,
        "acCode": "DDY",
        "acName": "涨跌动因",
        "isSys": 1
    },
    {
        "序号": 191,
        "acCode": "DDZ",
        "acName": "大单差分",
        "isSys": 1
    },
    {
        "序号": 192,
        "acCode": "DDF",
        "acName": "大单频率",
        "isSys": 1
    },
    {
        "序号": 193,
        "acCode": "SUPL",
        "acName": "主力集散线",
        "isSys": 1
    },
    {
        "序号": 194,
        "acCode": "SUPV",
        "acName": "主力净买量",
        "isSys": 1
    },
    {
        "序号": 195,
        "acCode": "SUPH",
        "acName": "主力活跃度",
        "isSys": 1
    },
    {
        "序号": 196,
        "acCode": "SUPAMO",
        "acName": "主力资金线",
        "isSys": 1
    },
    {
        "序号": 197,
        "acCode": "DDE排序",
        "acName": "DDE,用于排序",
        "isSys": 1
    },
    {
        "序号": 198,
        "acCode": "SUP排序",
        "acName": "SUP,用于排序",
        "isSys": 1
    },
    {
        "序号": 199,
        "acCode": "DDE力度",
        "acName": "DDE力度,用于排序",
        "isSys": 1
    },
    {
        "序号": 200,
        "acCode": "北上资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 201,
        "acCode": "两融资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 202,
        "acCode": "增减持资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 203,
        "acCode": "沪深ETF资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 204,
        "acCode": "打板资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 205,
        "acCode": "上榜资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 206,
        "acCode": "大宗交易",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 207,
        "acCode": "沪深涨跌停",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 208,
        "acCode": "炸板连板",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 209,
        "acCode": "开盘竞价比",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 210,
        "acCode": "开盘成交额",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 211,
        "acCode": "盘后成交额",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 212,
        "acCode": "散户线",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 213,
        "acCode": "市盈率",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 214,
        "acCode": "市净率",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 215,
        "acCode": "市现率",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 216,
        "acCode": "市销率",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 217,
        "acCode": "陆股通净买",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 218,
        "acCode": "股票质押比",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 219,
        "acCode": "央行资金",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 220,
        "acCode": "上榜标注",
        "acName": "云数据指标",
        "isSys": 1
    },
    {
        "序号": 221,
        "acCode": "TQ回测",
        "acName": "用于TQ策略的数据显示",
        "isSys": 1
    },
    {
        "序号": 222,
        "acCode": "SIXAI",
        "acName": "六脉神剑",
        "isSys": 1
    },
    {
        "序号": 223,
        "acCode": "WAVEKX",
        "acName": "波段K线",
        "isSys": 1
    },
    {
        "序号": 224,
        "acCode": "DKXH",
        "acName": "多空信号",
        "isSys": 1
    },
    {
        "序号": 225,
        "acCode": "R标记数",
        "acName": "R标记数(适用于券商)",
        "isSys": 1
    },
    {
        "序号": 226,
        "acCode": "G标记数",
        "acName": "G标记数(适用于券商)",
        "isSys": 1
    },
    {
        "序号": 227,
        "acCode": "形态大师",
        "acName": "形态大师(适用于券商)",
        "isSys": 1
    },
    {
        "序号": 228,
        "acCode": "主力密码",
        "acName": "主力密码(适用于券商)",
        "isSys": 1
    },
    {
        "序号": 229,
        "acCode": "分时宝",
        "acName": "分时宝(适用于券商)",
        "isSys": 1
    }
]

~~~

## 条件选股公式

~~~
[
    {
        "序号": 1,
        "acCode": "UPN",
        "acName": "连涨数天",
        "isSys": 1
    },
    {
        "序号": 2,
        "acCode": "DOWNN",
        "acName": "连跌数天",
        "isSys": 1
    },
    {
        "序号": 3,
        "acCode": "BIAS买入",
        "acName": "乖离率买入条件选股",
        "isSys": 1
    },
    {
        "序号": 4,
        "acCode": "BIAS卖出",
        "acName": "乖离率卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 5,
        "acCode": "BOLL买入",
        "acName": "布林带买入条件选股",
        "isSys": 1
    },
    {
        "序号": 6,
        "acCode": "BOLL卖出",
        "acName": "布林带卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 7,
        "acCode": "KD买入",
        "acName": "KD买入条件选股",
        "isSys": 1
    },
    {
        "序号": 8,
        "acCode": "KD卖出",
        "acName": "KD卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 9,
        "acCode": "W&R买入",
        "acName": "威廉指标买入条件选股",
        "isSys": 1
    },
    {
        "序号": 10,
        "acCode": "W&R卖出",
        "acName": "威廉指标卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 11,
        "acCode": "KDJ买入",
        "acName": "KDJ买入条件选股",
        "isSys": 1
    },
    {
        "序号": 12,
        "acCode": "KDJ卖出",
        "acName": "KDJ卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 13,
        "acCode": "MA买入",
        "acName": "均线买入条件选股",
        "isSys": 1
    },
    {
        "序号": 14,
        "acCode": "MA卖出",
        "acName": "均线卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 15,
        "acCode": "MACD买入",
        "acName": "MACD买入点条件选股",
        "isSys": 1
    },
    {
        "序号": 16,
        "acCode": "MACD卖出",
        "acName": "MACD卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 17,
        "acCode": "MTM买入",
        "acName": "MTM买入条件选股",
        "isSys": 1
    },
    {
        "序号": 18,
        "acCode": "MTM卖出",
        "acName": "MTM卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 19,
        "acCode": "RSI买入",
        "acName": "RSI买入条件选股",
        "isSys": 1
    },
    {
        "序号": 20,
        "acCode": "RSI卖出",
        "acName": "RSI卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 21,
        "acCode": "SAR买入",
        "acName": "抛物转向买入条件选股",
        "isSys": 1
    },
    {
        "序号": 22,
        "acCode": "SAR卖出",
        "acName": "抛物转向卖出条件选股",
        "isSys": 1
    },
    {
        "序号": 23,
        "acCode": "BBI金叉",
        "acName": "多空均线金叉",
        "isSys": 1
    },
    {
        "序号": 24,
        "acCode": "COSTXG",
        "acName": "获利盘选股",
        "isSys": 1
    },
    {
        "序号": 25,
        "acCode": "PRD",
        "acName": "穿透率(大于)",
        "isSys": 1
    },
    {
        "序号": 26,
        "acCode": "PRX",
        "acName": "穿透率(小于)",
        "isSys": 1
    },
    {
        "序号": 27,
        "acCode": "ASRD",
        "acName": "浮筹比例(大于)",
        "isSys": 1
    },
    {
        "序号": 28,
        "acCode": "ASRX",
        "acName": "浮筹比例(小于)",
        "isSys": 1
    },
    {
        "序号": 29,
        "acCode": "SUNBY",
        "acName": "阳包阴选股",
        "isSys": 1
    },
    {
        "序号": 30,
        "acCode": "A001",
        "acName": "低动态市盈率选股",
        "isSys": 1
    },
    {
        "序号": 31,
        "acCode": "A003",
        "acName": "营业利润率选股",
        "isSys": 1
    },
    {
        "序号": 32,
        "acCode": "A004",
        "acName": "市净率选股",
        "isSys": 1
    },
    {
        "序号": 33,
        "acCode": "A005",
        "acName": "次新股选股",
        "isSys": 1
    },
    {
        "序号": 34,
        "acCode": "A006",
        "acName": "PEG选股",
        "isSys": 1
    },
    {
        "序号": 35,
        "acCode": "A008",
        "acName": "巴菲特选股",
        "isSys": 1
    },
    {
        "序号": 36,
        "acCode": "A010",
        "acName": "轻资产小型成长股",
        "isSys": 1
    },
    {
        "序号": 37,
        "acCode": "A011",
        "acName": "可能的指标股或标的股",
        "isSys": 1
    },
    {
        "序号": 38,
        "acCode": "A012",
        "acName": "最近有回购或股权激励预案",
        "isSys": 1
    },
    {
        "序号": 39,
        "acCode": "A013",
        "acName": "最近北上资金大额增仓",
        "isSys": 1
    },
    {
        "序号": 40,
        "acCode": "B001",
        "acName": "集合竞价后选股",
        "isSys": 1
    },
    {
        "序号": 41,
        "acCode": "B002",
        "acName": "低开高走翻红",
        "isSys": 1
    },
    {
        "序号": 42,
        "acCode": "B003",
        "acName": "内外盘选股(上涨)",
        "isSys": 1
    },
    {
        "序号": 43,
        "acCode": "B004",
        "acName": "内外盘选股(下跌)",
        "isSys": 1
    },
    {
        "序号": 44,
        "acCode": "B005",
        "acName": "盘中活跃低价股",
        "isSys": 1
    },
    {
        "序号": 45,
        "acCode": "B006",
        "acName": "盘中分时出现金叉",
        "isSys": 1
    },
    {
        "序号": 46,
        "acCode": "B007",
        "acName": "沪深京涨跌停选股",
        "isSys": 1
    },
    {
        "序号": 47,
        "acCode": "B008",
        "acName": "长上影线选股",
        "isSys": 1
    },
    {
        "序号": 48,
        "acCode": "B009",
        "acName": "长下影线选股",
        "isSys": 1
    },
    {
        "序号": 49,
        "acCode": "B010",
        "acName": "开盘金额选股",
        "isSys": 1
    },
    {
        "序号": 50,
        "acCode": "B011",
        "acName": "牛来运转选股",
        "isSys": 1
    },
    {
        "序号": 51,
        "acCode": "C100",
        "acName": "N天内有跳空向上缺口",
        "isSys": 1
    },
    {
        "序号": 52,
        "acCode": "C101",
        "acName": "N日内创新高",
        "isSys": 1
    },
    {
        "序号": 53,
        "acCode": "C102",
        "acName": "N日内创新低",
        "isSys": 1
    },
    {
        "序号": 54,
        "acCode": "C103",
        "acName": "M日内阴线多于阳线",
        "isSys": 1
    },
    {
        "序号": 55,
        "acCode": "C104",
        "acName": "M日内阳线多于阴线",
        "isSys": 1
    },
    {
        "序号": 56,
        "acCode": "C105",
        "acName": "N日内上涨多于下跌",
        "isSys": 1
    },
    {
        "序号": 57,
        "acCode": "C106",
        "acName": "N日内下跌多于上涨",
        "isSys": 1
    },
    {
        "序号": 58,
        "acCode": "C107",
        "acName": "连续N天收阳线",
        "isSys": 1
    },
    {
        "序号": 59,
        "acCode": "C108",
        "acName": "连续N天收阴线",
        "isSys": 1
    },
    {
        "序号": 60,
        "acCode": "C110",
        "acName": "单日放量",
        "isSys": 1
    },
    {
        "序号": 61,
        "acCode": "C111",
        "acName": "阶段缩量",
        "isSys": 1
    },
    {
        "序号": 62,
        "acCode": "C112",
        "acName": "阶段放量",
        "isSys": 1
    },
    {
        "序号": 63,
        "acCode": "C113",
        "acName": "持续放量",
        "isSys": 1
    },
    {
        "序号": 64,
        "acCode": "C114",
        "acName": "持续缩量",
        "isSys": 1
    },
    {
        "序号": 65,
        "acCode": "C115",
        "acName": "间隔放量",
        "isSys": 1
    },
    {
        "序号": 66,
        "acCode": "C116",
        "acName": "放量上攻",
        "isSys": 1
    },
    {
        "序号": 67,
        "acCode": "C117",
        "acName": "温和放量上攻",
        "isSys": 1
    },
    {
        "序号": 68,
        "acCode": "C118",
        "acName": "突然放量",
        "isSys": 1
    },
    {
        "序号": 69,
        "acCode": "C119",
        "acName": "平台整理",
        "isSys": 1
    },
    {
        "序号": 70,
        "acCode": "C120",
        "acName": "小步碎阳",
        "isSys": 1
    },
    {
        "序号": 71,
        "acCode": "C123",
        "acName": "突破长期盘整",
        "isSys": 1
    },
    {
        "序号": 72,
        "acCode": "C124",
        "acName": "阶段强于大盘",
        "isSys": 1
    },
    {
        "序号": 73,
        "acCode": "C125",
        "acName": "阶段弱于大盘",
        "isSys": 1
    },
    {
        "序号": 74,
        "acCode": "C126",
        "acName": "大盘同步选股",
        "isSys": 1
    },
    {
        "序号": 75,
        "acCode": "C127",
        "acName": "N日内强势股",
        "isSys": 1
    },
    {
        "序号": 76,
        "acCode": "C128",
        "acName": "N天内出现以涨停收盘",
        "isSys": 1
    },
    {
        "序号": 77,
        "acCode": "C129",
        "acName": "N天内出现涨停",
        "isSys": 1
    },
    {
        "序号": 78,
        "acCode": "C130",
        "acName": "N天内经常涨停",
        "isSys": 1
    },
    {
        "序号": 79,
        "acCode": "C131",
        "acName": "下跌多日再放量上涨",
        "isSys": 1
    },
    {
        "序号": 80,
        "acCode": "C132",
        "acName": "跳空高开或低开",
        "isSys": 1
    },
    {
        "序号": 81,
        "acCode": "C133",
        "acName": "拉升后多日调整",
        "isSys": 1
    },
    {
        "序号": 82,
        "acCode": "C134",
        "acName": "昨日底部十字星",
        "isSys": 1
    },
    {
        "序号": 83,
        "acCode": "C135",
        "acName": "价量渐低后阳包阴",
        "isSys": 1
    },
    {
        "序号": 84,
        "acCode": "MSTAR",
        "acName": "早晨之星",
        "isSys": 1
    },
    {
        "序号": 85,
        "acCode": "SWORD",
        "acName": "剑",
        "isSys": 1
    },
    {
        "序号": 86,
        "acCode": "TLFZ",
        "acName": "天量法则",
        "isSys": 1
    },
    {
        "序号": 87,
        "acCode": "GREEN4",
        "acName": "四串阴",
        "isSys": 1
    },
    {
        "序号": 88,
        "acCode": "RED4",
        "acName": "四串阳",
        "isSys": 1
    },
    {
        "序号": 89,
        "acCode": "YYD",
        "acName": "鸳鸯底",
        "isSys": 1
    },
    {
        "序号": 90,
        "acCode": "CSFR",
        "acName": "出水芙蓉",
        "isSys": 1
    },
    {
        "序号": 91,
        "acCode": "CSFR2",
        "acName": "出水芙蓉II",
        "isSys": 1
    },
    {
        "序号": 92,
        "acCode": "NHIGH",
        "acName": "近日创历史新高",
        "isSys": 1
    },
    {
        "序号": 93,
        "acCode": "NLOW",
        "acName": "近日创历史新低",
        "isSys": 1
    },
    {
        "序号": 94,
        "acCode": "XRDS",
        "acName": "旭日初升",
        "isSys": 1
    },
    {
        "序号": 95,
        "acCode": "QTDS",
        "acName": "蜻蜓点水",
        "isSys": 1
    },
    {
        "序号": 96,
        "acCode": "DTPL",
        "acName": "均线多头排列",
        "isSys": 1
    },
    {
        "序号": 97,
        "acCode": "KTPL",
        "acName": "均线空头排列",
        "isSys": 1
    },
    {
        "序号": 98,
        "acCode": "QSZL",
        "acName": "强势整理",
        "isSys": 1
    },
    {
        "序号": 99,
        "acCode": "W103",
        "acName": "高开大阴线",
        "isSys": 1
    },
    {
        "序号": 100,
        "acCode": "W104",
        "acName": "低开大阳线",
        "isSys": 1
    },
    {
        "序号": 101,
        "acCode": "W105",
        "acName": "跳空缺口选股",
        "isSys": 1
    },
    {
        "序号": 102,
        "acCode": "W106",
        "acName": "单阳不破选股",
        "isSys": 1
    },
    {
        "序号": 103,
        "acCode": "W107",
        "acName": "回补跳空向上缺口",
        "isSys": 1
    },
    {
        "序号": 104,
        "acCode": "RUBLINE",
        "acName": "揉搓线",
        "isSys": 1
    },
    {
        "序号": 105,
        "acCode": "OLDDUCK",
        "acName": "老鸭头",
        "isSys": 1
    },
    {
        "序号": 106,
        "acCode": "WISEWAY",
        "acName": "仙人指路",
        "isSys": 1
    },
    {
        "序号": 107,
        "acCode": "SP",
        "acName": "低点搜寻",
        "isSys": 1
    },
    {
        "序号": 108,
        "acCode": "TP",
        "acName": "突破",
        "isSys": 1
    }
]
~~~

## 专家系统公式

~~~
[
    {
        "序号": 1,
        "acCode": "MACD",
        "acName": "MACD专家系统",
        "isSys": 1
    },
    {
        "序号": 2,
        "acCode": "KDJ",
        "acName": "KDJ专家系统",
        "isSys": 1
    },
    {
        "序号": 3,
        "acCode": "BOLL",
        "acName": "布林带专家系统",
        "isSys": 1
    },
    {
        "序号": 4,
        "acCode": "MA",
        "acName": "均线专家系统",
        "isSys": 1
    },
    {
        "序号": 5,
        "acCode": "EXPMA",
        "acName": "EXPMA专家系统",
        "isSys": 1
    },
    {
        "序号": 6,
        "acCode": "CCI",
        "acName": "CCI专家系统",
        "isSys": 1
    },
    {
        "序号": 7,
        "acCode": "BIAS",
        "acName": "乖离率专家系统",
        "isSys": 1
    },
    {
        "序号": 8,
        "acCode": "DMI",
        "acName": "趋向专家系统",
        "isSys": 1
    },
    {
        "序号": 9,
        "acCode": "KD",
        "acName": "KD指标专家系统",
        "isSys": 1
    },
    {
        "序号": 10,
        "acCode": "RSI",
        "acName": "相对强弱专家系统",
        "isSys": 1
    },
    {
        "序号": 11,
        "acCode": "MTM",
        "acName": "动力指标专家系统",
        "isSys": 1
    },
    {
        "序号": 12,
        "acCode": "PSY",
        "acName": "PSY心理线专家系统",
        "isSys": 1
    },
    {
        "序号": 13,
        "acCode": "ROC",
        "acName": "变动速率专家系统",
        "isSys": 1
    },
    {
        "序号": 14,
        "acCode": "VR",
        "acName": "VR容量比率专家系统",
        "isSys": 1
    },
    {
        "序号": 15,
        "acCode": "DPSJ",
        "acName": "大盘随机专家系统",
        "isSys": 1
    }
]
~~~

## 五彩K线公式


useful links


通达信公式系统官方文档

https://help.tdx.com.cn/gspt/docs/markdown/tdxgs-gsxt/tdxgs-1d1knh5507fqo.html

https://help.tdx.com.cn/gspt/docs/markdown/tdxgs-1d1k7biu16p6s/tdxgs-1d1oq8nmgnm20.html

