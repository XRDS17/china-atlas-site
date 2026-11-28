# 数据来源和许可

## 史料口径

- 主文本为胡焕庸《缩小省区方案之一》，《社会公论》第三卷第二、三期，1948 年，刊页 4–8。作者说明这是民国二十九年国防最高委员会省制问题设计委员会通过的原案。叠置规则按扫描原文校读，涉及不清楚的省会或边界保持空值。[国家图书馆扫描件](https://upload.wikimedia.org/wikipedia/commons/b/b3/NLC404-01J001369-36595_%E7%A4%BE%E6%9C%83%E5%85%AC%E8%AB%96_1948%E5%B9%B43%E5%8D%B72%E2%80%9303%E6%9C%9F.pdf)
- 原刊合计 66 个省区，提及内地 48 省和东北九省，东北段未列九省的名称及县表。南京大学校友资料可作研究经过及省区数的旁证。西藏地方在原文中暂免调整，按历史范围套合现代县界。蒙古国现行苏木和区可编辑，1940 年拟议归属待核。唐努乌梁海相关区域目前作为地理背景。[南京大学校友网](https://alumni.nju.edu.cn/d4/08/c57639a644104/pagem.htm) · [西藏自治区政府沿革](https://www.xizang.gov.cn/rsxz/lsyg/)
- 1943 年《缩小省区辖境与命名之商榷》目录按 64 省及蒙古、西藏二地区著录。1945 年《缩小省区草案》附有属县表和草图。1945 年县表的东北省名包括龙江、滨江、同江、延吉等，名称与 1947 年国民政府区划不同。两组版本按年份标明。[1943 年扫描件](https://commons.wikimedia.org/wiki/File:NLC416-12jh003642-44227_縮小省區轄境與命名之商榷.pdf) · [1945 年扫描件](https://commons.wikimedia.org/wiki/File:NLC416-11jh006762-56532_縮小省區草案.pdf)
- 附带的图闻天下链接为现代文章，供辨认民国至今区划变化。原案边界据原文、CHGIS 和 Virtual Shanghai 处理。[图闻天下](https://twtx.17ditu.com/zimeiti/guandian/206.html)

## 历史映射

`data/hu-1940.csv` 保留原案名称、原刊页码、明确见于原著的省会和原文依据摘要。旧省会主要记法置于单独字段。未核实条目为空。

`data/hu-1911-crosswalk.csv` 将原案点名的府州及其可辨认的清末府州映射到拟议省区。使用 CHGIS V6 的 1911 年县、府图层。县面和现代几何转换到阿尔伯斯等积投影后叠置，按拟议省累计面积。第一候选覆盖率低于 65%，或第二候选超过 27% 时留待校核。重合率达到 85% 的自动映射最高标为中置信度。CHGIS 反映清末政区，历史沿革仍需核查。可搜索其旧名和县治区位。[CHGIS V6 1911 UTF，CC0](https://doi.org/10.7910/DVN/HHVVHX)

原案延续或更名的部分边省使用 Virtual Shanghai 的 1928–1945 省界叠置，覆盖率达到 76% 才接纳为候选，达到 92% 为中置信度。伊克昭盟、额济纳旗、晃县和威宁等按原著明示单独处理。原案未覆盖或缺少证据的县留空，用户编辑记录独立保存。[Virtual Shanghai，ENP-China，CC0](https://www.virtualshanghai.net/Data/Tables?ID=198)

CHGIS 第一候选重叠率至少 48%，并且第二候选不超过 36% 时可保留为「跨界暂配」。东北用 Virtual Shanghai 的 1947–1949 年省界作参照，覆盖至少 58% 才使用，逐县显示「1947 年东北九省」。九省名称经 1947 年地图和档案事件核对，地图守望者的图文整理用于查找版本线索。[中央研究院数位典藏](https://ascdc.digitalarchives.tw/collection_7263797.html) · [国立公共资讯图书馆](https://edata.nlpi.edu.tw/CNH/event/event.aspx?ID=0000492) · [地图守望者](https://m.chizusekai.com/nd.jsp?id=601)

1945 年县表校读记录在 `data/hu-1945-checks.csv`，详情可跳转扫描页。此表以 PDF 页序为准，属县表见第 57–75 页，草图见第 76 页。海门、启东与 1940 方案的通海范围吻合，榆阳、神木与旧榆林道吻合，结合现行政区沿革作低置信度暂配。其他县表条目供核对旧名和后续方案归属。[崇明区沿革](https://www.shcm.gov.cn/zjcm/006001/enterto.html) · [榆林地区志](https://dfz.shaanxi.gov.cn/zslm/fzzlk/xbsxsxz/xbsxz/yls_16204/201405/P020240923617990484610.pdf)

现代拆分、新设县区优先核对前身与主体旧界，13 条人工校读及链接见 `data/administrative-successions.csv`。跨界时，旧县省区合计覆盖达到 54%、且领先次候选至少 12 个百分点的明确多数，可作为低置信度暂配。历史保留区在没有县级证据时，至少须覆盖 55%、领先次候选至少 17 个百分点。西藏地方采用 Virtual Shanghai 1928–1945 年图层并保留西康的独立表达。此版覆盖 2,708 个单元，其中 48 个归西藏地方，522 个仍待核实。[民国历史省界](https://www.virtualshanghai.net/Data/Tables?ID=198) · [西康沿革](https://dfzb.abazhou.gov.cn/abzdfsbgs/c104049/201811/fbcd45bb718a40d2a594950ca045b86f.shtml)

## 现代区划与底图

| 图层 | 来源与口径 |
| --- | --- |
| 大陆省、市、县和澳门 | CTAmap v2.0，2026 年 1 月 1 日快照，WGS84，CC BY 4.0。采用来源的区划编码和层级。东莞、中山、嘉峪关、儋州等直管单元保留来源编码，澳门按特别行政区整体作为编辑单元。中朝共有水域保留在参考背景。 |
| 蒙古国苏木和区 | geoBoundaries MNG ADM2，2021，蒙古国国家统计局和 OCHA ROAP，CC BY 3.0 IGO。省级参照取 geoBoundaries ADM1，2017，ODbL，保留该部分数据的原许可。中文省名按蒙古国驻华使馆资料。 |
| 台湾县市 | 国土测绘中心 2025 年县市界，政府资料开放授权条款第 1 版，使用有版本号的 GeoJSON 镜像。使用实际 22 县市层级，包括直辖市。 |
| 香港十八区 | 香港特别行政区政府民政事务总署，通过 DATA.GOV.HK 发布。按原政府数据保留区号和繁体区名。 |
| 地形与自然地理 | 全国用本地 Natural Earth Gray Earth 3.2.0 和 Natural Earth 1:10m 水系。细看时由 AWS Terrain Tiles 的 Terrarium 高程瓦片实时晕渲，OpenStreetMap 补充细水系、地表覆盖和海拔较高的山峰。重要自然与文化地点保留来源，部分遗产位置使用 UNESCO 公布的参考点。 |
| 现代交通 | 全国区域级用 Natural Earth 道路、铁路。细看时加载 OpenFreeMap 提供的 OpenStreetMap / OpenMapTiles 矢量，按真实路线突出干线公路和铁路，标示已有国道、省道路线编号。矢量瓦片对普速和高速铁路的区分仍不完整，统一显示为铁路。 |
| 现实边界 | Natural Earth 国界数据。国际陆界与有争议或性质未定线段分样式显示。其边界表达与可编辑的拟议省区数据相互独立。 |

[CTAmap](https://doi.org/10.5281/zenodo.22179207) · [蒙古国 ADM2](https://www.geoboundaries.org/api/current/gbOpen/MNG/ADM2/) · [蒙古国 ADM1](https://www.geoboundaries.org/api/current/gbOpen/MNG/ADM1/) · [蒙古国驻华使馆](https://beijing.embassy.mn/subcategory/1227) · [台湾县市](https://data.gov.tw/dataset/32158) · [台湾 GeoJSON 版本](https://geo.maderaojen.me/) · [香港十八区](https://data.gov.hk/en-data/dataset/hk-had-json1-hong-kong-administrative-boundaries) · [香港开放数据条款](https://data.gov.hk/en/terms-and-conditions) · [Natural Earth 使用条款](https://www.naturalearthdata.com/about/terms-of-use/)

精细晕渲服务使用 AWS 开放数据集，底层 DEM 由不同机构提供，详见数据登记的来源与许可。详细路网和水系由浏览器联网直接请求，OSM 数据适用 ODbL，瓦片由 OpenFreeMap 提供。[AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) · [OpenFreeMap](https://openfreemap.org/) · [OpenStreetMap 署名与许可](https://www.openstreetmap.org/copyright) · [OpenMapTiles 图层结构](https://openmaptiles.org/schema/)

水运干线标出 Natural Earth 已命名的长江宜宾以下、西江下游中心线。航段资料参考交通运输部规划，这些线用于阅读区域交通，航行条件以最新官方航道通告为准。[全国内河航道与港口布局规划](https://xxgk.mot.gov.cn/2020/jigou/zhghs/202006/t20200630_3320034.html)

## 统计参考

- 面积按现代边界在 WGS84 椭球上计算，拟议省按下辖单元面积合计。面积可能受源边界粒度、岛屿、滨海及跨源差异影响。
- Vite 构建时将统计数据编入站点资源。展开统计时可直接读取，来源链接用于查阅原资料。
- 大陆省级现行区划的 2024 年末人口和现价 GDP 来自《中国统计年鉴 2025》，表 2-5 和 3-9，后者为年鉴发布时的初步核算值。[表 2-5](https://www.stats.gov.cn/sj/ndsj/2025/html/C02-05.jpg) · [表 3-9](https://www.stats.gov.cn/sj/ndsj/2025/html/C03-09.jpg)
- 北京 16 区的 2024 年常住人口和现价 GDP 来自《北京区域统计年鉴 2025》。分区 GDP 按年鉴发布时的初步核算口径，独立经开区数据未重复分摊。自定义范围的 GDP 仅汇总口径一致且已覆盖的单元。[常住人口表 2-1](https://hgk.tjj.beijing.gov.cn/2025qynj/qynj/zk/html/2-01.jpg) · [GDP 表 2-4](https://hgk.tjj.beijing.gov.cn/2025qynj/qynj/zk/html/2-04.jpg)
- 市县逐条优先取已核实的较新公报，其次使用 2020 年第七次全国人口普查。七普快照匹配城区或区县 2,826 个、地级 333 个。表格由 City Population（Thomas Brinkhoff）整理，从其 2020 年 11 月 1 日人口列按行政编码及现名或别名匹配，不同区划版本可能有沿革误差。[国家统计局分县资料](https://www.stats.gov.cn/zs/tjwh/tjkw/tjzl/202302/t20230220_1913738.html) · [City Population 地级表](https://www.citypopulation.de/en/china/admin/) · [CC BY 3.0 使用条款](https://www.citypopulation.de/en/help/termsofuse/)
- 江苏分县表摘录 94 个现行单元中的可匹配行，按指标各有 93 条。开发区独立行未重复计入；两个 OCR 异常数值保留待核。南京、苏州、杭州、武汉、广州、深圳及部分区县有 2025 年公报记录，见 `data/statistics-reports.csv`。[《江宁统计年鉴》江苏分县表](https://www.jiangning.gov.cn/sjfb/tjnj/202511/P020251105401626891883.pdf)
- 没有完整同年同口径人口汇总的区域使用 WorldPop 2025 年 R2025A v1 约 1 km 人口网格。按像元和县域相交比例汇总，属于模型估计。覆盖不足时显示覆盖单元比例，完整覆盖才计算整体人口密度。自定义区域仅汇总同来源、同年和同货币 GDP，可显示部分覆盖。[WorldPop，CC BY 4.0](https://doi.org/10.5258/SOTON/WP00845)

## 几何检查

构建记录 WGS84 坐标、修复的无效面、覆盖校验、交叠、共边及无陆上邻接单元。动态边界取真共边，因此接点接触和水面相隔不构成陆上邻接。不同来源接缝及源图中少量重叠仍需逐段校核。对不满足 coverage simplification 条件的数据，按单个面保持几何有效性简化。着色和点选直接使用同一套县域几何。图层和数据版本的下载地址及校验和见 `data/source-inputs.json`。
