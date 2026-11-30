# 数据来源和许可

## 史料口径

- 主文本为胡焕庸《缩小省区方案之一》，《社会公论》第三卷第二、三期，1948 年，刊页 4–8。作者说明这是民国二十九年国防最高委员会省制问题设计委员会通过的原案。叠置规则按扫描原文校读，涉及不清楚的省会或边界保持空值。[国家图书馆扫描件](https://upload.wikimedia.org/wikipedia/commons/b/b3/NLC404-01J001369-36595_%E7%A4%BE%E6%9C%83%E5%85%AC%E8%AB%96_1948%E5%B9%B43%E5%8D%B72%E2%80%9303%E6%9C%9F.pdf)
- 原刊合计 66 个省区，提及内地 48 省和东北九省，东北段未列九省的名称及县表。南京大学校友资料可作研究经过及省区数的旁证。西藏地方在原文中暂免调整，按历史范围套合现代县界。蒙古国以整体地理背景呈现，保留地形、城镇、水系和交通。唐努乌梁海相关区域目前作为地理背景。[南京大学校友网](https://alumni.nju.edu.cn/d4/08/c57639a644104/pagem.htm) · [西藏自治区政府沿革](https://www.xizang.gov.cn/rsxz/lsyg/)
- 1943 年《缩小省区辖境与命名之商榷》目录按 64 省及蒙古、西藏二地区著录。1945 年《缩小省区草案》附有属县表和草图。1945 年县表的东北省名包括龙江、滨江、同江、延吉等，名称与 1947 年国民政府区划不同。两组版本按年份标明。[1943 年扫描件](https://commons.wikimedia.org/wiki/File:NLC416-12jh003642-44227_縮小省區轄境與命名之商榷.pdf) · [1945 年扫描件](https://commons.wikimedia.org/wiki/File:NLC416-11jh006762-56532_縮小省區草案.pdf)
- 附带的图闻天下链接为现代文章，供辨认民国至今区划变化。原案边界据原文、CHGIS 和 Virtual Shanghai 处理。[图闻天下](https://twtx.17ditu.com/zimeiti/guandian/206.html)

## 历史映射

`data/hu-1940.csv` 保留原案名称、原刊页码、明确见于原著的省会和原文依据摘要。旧省会主要记法置于单独字段。未核实条目为空。

`data/hu-1911-crosswalk.csv` 将原案点名的府州及其可辨认的清末府州映射到拟议省区。使用 CHGIS V6 的 1911 年县、府图层。县面和现代几何转换到阿尔伯斯等积投影后叠置，按拟议省累计面积。第一候选至少覆盖 48%，第二候选超过 36% 时要求第一候选达到 54% 且领先至少 12 个百分点。低于 65% 或第二候选超过 27% 的入选单位按跨界暂配；自动映射最高标为中置信度。CHGIS 反映清末政区，历史沿革仍需核查。可搜索其旧名和县治区位。[CHGIS V6 1911 UTF，CC0](https://doi.org/10.7910/DVN/HHVVHX)

原案延续或更名的部分边省使用 Virtual Shanghai 的 1928–1945 省界叠置，重合率达到 76% 可直接采用，达到 92% 为中置信度。伊克昭盟、额济纳旗、晃县和威宁等按原著明示单独处理。有历史资料可循时，留空县按沿革和旧界暂配，逐条记录依据。港澳按研究时点实际管治单列，用户可自行编辑。[Virtual Shanghai，ENP-China，CC0](https://www.virtualshanghai.net/Data/Tables?ID=198)

CHGIS 第一候选重叠率至少 48%，并且第二候选不超过 36% 时可保留为「跨界暂配」。东北采用胡焕庸本人 1945 年附表四的龙江、呼伦、黑河、同江、滨江、延吉、洮安、辽河、白山。1948 年刊载的 1940 年原案省略东北九省细目。县表按 PDF 页序 71–73 校读，后设单元按地方志或 CHGIS 旧县主体范围套合。1947 年政府区划独立收录在县级证据中，作为后续历史对照。对仍无县表对应的单元，1947 年辽宁、合江和安东与胡案县表样本集中于辽河、同江、白山，单元覆盖至少 77% 才按这一关系暂配。吉林、黑龙江、辽北等版本之间存在交叉，按县表、沿革或邻接的明确史据分别核定。[中央研究院数位典藏](https://ascdc.digitalarchives.tw/collection_7263797.html) · [国立公共资讯图书馆](https://edata.nlpi.edu.tw/CNH/event/event.aspx?ID=0000492) · [地图守望者](https://m.chizusekai.com/nd.jsp?id=601)

1945 年县表校读记录在 `data/hu-1945-checks.csv`，详情可跳转扫描页。此表以 PDF 页序为准，属县表见第 57–75 页，草图见第 76 页。海门、启东与 1940 方案的通海范围吻合，榆阳、神木与旧榆林道吻合，结合现行政区沿革作低置信度暂配。其他县表条目供核对旧名和后续方案归属。[崇明区沿革](https://www.shcm.gov.cn/zjcm/006001/enterto.html) · [榆林地区志](https://dfz.shaanxi.gov.cn/zslm/fzzlk/xbsxsxz/xbsxz/yls_16204/201405/P020240923617990484610.pdf)

现代拆分、新设县区优先核对前身与主体旧界。含雅安、西昌、察哈尔边县及东北新设县区的沿革及链接见 `data/administrative-successions.csv`。原案保留的旧省以等积叠置至少 55%、领先次候选至少 17 个百分点为低置信度候选。无直接县表证据时，旧界叠置与已校核相邻县的归属相符才暂配；同一地级区域的多个邻县已有一致史据时，也可依连续范围暂配，且不以新推断结果继续外推。西藏与西康参照原案、地方志及旧省界独立表达。旧蒙古国 339 个单元从地图移除，旧编辑及省会关联可随方案导出。[民国历史省界](https://www.virtualshanghai.net/Data/Tables?ID=198) · [西康建省](https://www.yadsfz.org.cn/news/dsfz_0701/2022630/4281.html) · [牡丹江沿革](https://www.hljszw.org.cn/home/book/info/get_id/264330.html)

此版共有 2,891 个可编辑单元，2,744 个已有归属，128 个待核，另有港澳 19 个单列。西藏收录 51 个现代县级单元。东北有 165 个单元直接采用作者附表，另有 47 个依据 1947 年历史区划暂配。本次借舟山档案、川西北旧县档案和黑龙江沿革补核定海、岱山、普陀、松潘、理县、黑水、五大连池；各县原始链接保存在沿革表。

1945 年属县表是胡焕庸的后续修订，本项目已校读的条目在县级历史依据中附扫描页码。区界差异按相邻单元的共边比较。史料置信度使用由浅米褐到深灰绿的连续色带，依据证据等级、证据类型及可用的空间重合率形成相对强度，图中颜色不代表准确率。港澳单列。

## 现代区划与底图

| 图层 | 来源与口径 |
| --- | --- |
| 大陆省、市、县和澳门 | CTAmap v2.0，2026 年 1 月 1 日快照，WGS84，CC BY 4.0。采用来源的区划编码和层级。东莞、中山、嘉峪关、儋州等直管单元保留来源编码，澳门按特别行政区整体作为编辑单元。中朝共有水域保留在参考背景。 |
| 蒙古国 | 使用 Natural Earth 的整体国境及城镇，区域交通和水系使用与地图其余地区相同的图层。 |
| 台湾县市 | 国土测绘中心 2025 年县市界，政府资料开放授权条款第 1 版，使用有版本号的 GeoJSON 镜像。使用实际 22 县市层级，包括直辖市。 |
| 香港十八区 | 香港特别行政区政府民政事务总署，通过 DATA.GOV.HK 发布。按原政府数据保留区号和繁体区名。 |
| 地形与自然地理 | 全国用本地 Natural Earth Gray Earth 3.2.0 和 Natural Earth 1:10m 水系。细看时由 AWS Terrain Tiles 的 Terrarium 高程瓦片实时晕渲，OpenStreetMap 补充细水系、地表覆盖和海拔较高的山峰。重要自然与文化地点保留来源，部分遗产位置使用 UNESCO 公布的参考点。 |
| 现代交通 | Natural Earth 提供骨干道路、备用铁路和 20 个主要港区参考点。OpenFreeMap 显示 OSM 的 G、S 编号路线，深度放大后补 X 编号道路，隐去匝道、城市支路及铁路站场线。OpenRailwayMap 按已标注线路最高速度区分 250 km/h 及以上线路，缺速度时沿用普通干线符号。主要客运站用本地选录的 43 个 OSM 枢纽坐标，可搜索和点选。 |
| 现实边界 | Natural Earth 国界数据。国际陆界与有争议或性质未定线段分样式显示。其边界表达与可编辑的拟议省区数据相互独立。 |

[CTAmap](https://doi.org/10.5281/zenodo.22179207) · [台湾县市](https://data.gov.tw/dataset/32158) · [台湾 GeoJSON 版本](https://geo.maderaojen.me/) · [香港十八区](https://data.gov.hk/en-data/dataset/hk-had-json1-hong-kong-administrative-boundaries) · [香港开放数据条款](https://data.gov.hk/en/terms-and-conditions) · [Natural Earth 使用条款](https://www.naturalearthdata.com/about/terms-of-use/)

精细晕渲服务使用 AWS 开放数据集，底层 DEM 由不同机构提供，详见数据登记的来源与许可。详细路网和水系由浏览器联网直接请求，OSM 数据适用 ODbL，瓦片由 OpenFreeMap 提供。[AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) · [OpenFreeMap](https://openfreemap.org/) · [OpenStreetMap 署名与许可](https://www.openstreetmap.org/copyright) · [OpenMapTiles 图层结构](https://openmaptiles.org/schema/)

航道中心线采用 Natural Earth 的已知河段和 OpenStreetMap 的有名水道，按 `data/navigation-reaches.json` 的航段和空间窗口筛选。全国和区域用概化中心线，京杭运河及长三角、珠三角骨干航道使用本地 OSM 命名中心线，区域尺度即可显示。其覆盖取决于源数据中的命名线段，邻接航道和桥闸仍会随在线详图更新。普通河流、骨干水运与一般航道分样式表示。航段是制图范围近似，航行条件以最新官方航道通告为准。[全国内河航道与港口布局规划](https://xxgk.mot.gov.cn/2020/jigou/zhghs/202006/t20200630_3320034.html) · [2024 年规划建设意见](https://app.www.gov.cn/govdata/gov/202406/18/516251/article.html) · [高等级航道起讫点](https://www.sh.msa.gov.cn/u/cms/www1616632215038.pdf)

OSM 骨干航道和主要车站单独提供可下载的 ODbL 数据快照。更新航道时，可从 ArcGIS 的 OSM Asia Waterways 图层按 `data/navigation-reaches.json` 中省略 Natural Earth 编号的条目查询 `name`，套合航段窗口、合并同名中心线并适度简化。车站从锁定的 Railway Routes 数据包中按已选录的 `osmName` 提取 WGS84 坐标。局部缺少命名线路或车站时可逐条补校。

[OSM 航道快照](./osm-canals.json) · [OSM 车站快照](./osm-rail-hubs.json) · [OSM 亚洲水道镜像](https://services-ap1.arcgis.com/iA7fZQOnjY9D67Zx/ArcGIS/rest/services/OSM_AS_Waterways/FeatureServer/0) · [Railway Routes 2026.9.1](https://www.npmjs.com/package/@railroute-ts/china/v/2026.9.1) · [© OpenStreetMap 贡献者，ODbL](https://www.openstreetmap.org/copyright)

## 专题统计

- 流域总览采用世界银行《Major River Basins of the World》（CC BY 4.0）的 15 个汇水区域。放大后采用 HydroATLAS v1（CC BY 4.0）第 7 级子流域，沿 `NEXT_DOWN` 合并入选出口的上游单元，以两档显示 33 个支流汇水区，出口记录见 `data/tributary-outlets.csv`。边界经过概化。县级面积统计统一按总览流域计算，避免主支流嵌套面积重复计入。[世界银行](https://datacatalog.worldbank.org/infrastructure-data/search/dataset/0041426/major-river-basins-of-the-world) · [HydroATLAS](https://doi.org/10.6084/m9.figshare.9890531.v1)
- 历史人文收录 8 个传统文化区域标注、355 个清末府州厅治所，以及 930 个汉语方言和 151 个其他语言调查点。文化区域按史料选取核心区位；清末治所取 CHGIS 1911 府级治所点坐标，今属县级单元以现代边界查询。汉语方言采用 Huang、Grieve、Jiao 等随文开放数据的六类模糊聚类（2000–2008 年调查）。点位核心与边缘按不同权重生成渐隐色带，并保留覆盖不足和过渡地带。少数民族语言调查点选自中国语言资源保护工程的 Yuzhu Liang 等 2023 年论文随附数据，只收录可核查语种和坐标。 文化区域的逐条来源收录于源码的 `data/cultural-regions.csv`。 [CHGIS，CC0](https://doi.org/10.7910/DVN/HHVVHX) · [汉语方言研究](https://doi.org/10.1515/ling-2021-0138) · [方言数据，CC BY 4.0](https://doi.org/10.5281/zenodo.10697975) · [语言调查资料，CC BY 4.0](https://doi.org/10.1057/s41599-023-01969-4)
- 人口密度采用 WorldPop R2025A 2025 年模型估计。先按约 5 公里宽的 Web Mercator 网格汇总人数，再按各纬度网格的实地球面面积换算为人/平方公里，使用对数色阶。省域详情的人口密度使用完整覆盖的同口径人口与面积。1935 年瑷珲—腾冲线按现代位置作地图示意。[WorldPop](https://doi.org/10.5258/SOTON/WP00845) · [胡焕庸线研究](https://www.geog.com.cn/CN/abstract/article/0375-5444/46535)
- 土地用途采用地表覆盖数据，使用 ESA WorldCover 2021 v200 的 Terrascope WMS 概览，按本地图的县域范围遮罩。经重采样的 WMS 像元按最接近的原始分类色映射至低饱和调色板，概览只用于制图。较大比例尺使用 OSM 林地、草地与农田补充近景。面积统计需直接使用分类栅格。© ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021) processed by ESA WorldCover consortium. [ESA WorldCover](https://esa-worldcover.org/en/data-access) · [许可与制图署名](https://github.com/ESA-WorldCover/esa-worldcover-datasets)
- 资源矿产新增 1,358 条 USGS 矿山、矿床、油气田及勘查记录，另收录 108 座同源非煤电站。来源为 2026 年版 GeoPDF 随附 GeoPackage，主要设施资料反映 2023 年前后的收录情况。矿山、采石场和油气田按设施编号合并矿种。电站收录 1,500 MW 及以上水电、核电、天然气等，以及 100 MW 及以上风电和光伏。旧版的 108 个大型煤电站、156 个重点矿床和 316 个大型历史煤矿点继续保留，旧煤矿代表截至 2001 年的记录。[USGS 中国矿产图集](https://doi.org/10.3133/ofr20261018) · [USGS 原数据](https://doi.org/10.5066/P9HK2K8I) · [煤电 CC BY 4.0 镜像](https://datasource.kapsarc.org/explore/dataset/global-coal-plant-tracker/) · [USGS 旧矿床](https://pubs.usgs.gov/of/2005/1294/c/) · [USGS 历史煤矿](https://pubs.usgs.gov/of/2014/1219/)
- 县域统计统一采用 2024 年，展示人均地区生产总值 724 个单元和全体居民人均可支配收入 382 个单元。暂以可核对的省级覆盖表为各地底册，优先收录官方直接发布值，再用地市和县级年鉴、公报补缺。区划编码以本图登记表为准。同名县区按地级归属核对，跳过行政区汇总行和独立开发区，对常住人口与 GDP 缺任一项的县不估算。北京和江苏使用同年 GDP 除以年末常住人口，详情标记为估算。 [北京区域年鉴](https://hgk.tjj.beijing.gov.cn/2025qynj/qynj/zk/html/2-13.jpg) · [江苏分县表](https://www.jiangning.gov.cn/sjfb/tjnj/202511/P020251105401626891883.pdf) · [广东分县表](https://www.heyuan.gov.cn/zjhy/hygk/hynj/sxyzyjjzb/content/post_683873.html) · [河南分县表](https://oss.henan.gov.cn/sbgt-wztipt/attachment/hntjj/hntj/lib/tjnj/2025/zk/lefte.htm)
- 省级覆盖表补充云南 129 个、福建 83 个、甘肃 87 个、吉林 39 个人均 GDP，以及湖南 122 个居民收入。福建年鉴表 21-1 为人均 GDP，表 21-5 分列城乡，未作为全体居民收入录入。湖南取怀化年鉴附录第 316–318 页的全体居民列，附录列作「邵阳市」的 40,583 元条目与邵东市统计公报核对后归入邵东市。另收入玉溪、铜陵的全体居民收入。 [云南县级表，印刷页 228–232](https://www.baoshan.gov.cn/info/7106/10338634.htm) · [福建年鉴表 21-1](https://tjj.fujian.gov.cn/tongjinianjian/dz2025/zk/html/21-01.jpg) · [湖南县级表](https://www.huaihua.gov.cn/tjj/c134105/202601/c82ed0aed4804640823476fd79c7de7e/files/ef655b3ceeb447eab30c6147fae15e16.pdf) · [甘肃分县表](https://www.hcx.gov.cn/Upload/main/InfoPublicity/PublicInformation/File/2026/01/05/2025%E5%B9%B4%E7%BB%9F%E8%AE%A1%E5%B9%B4%E9%89%B4.pdf#page=236) · [吉林分县表](https://tjj.jl.gov.cn/tjsj/tjnj/2025/html/20-2.html) · [玉溪居民收入表](https://m.yuxi.gov.cn/u/cms/yxszfxxgk/202601/05181012stvh.pdf) · [铜陵居民收入表](https://tjj.tl.gov.cn/tlstjj/c00143/2015604395212595200/4A3lMyte.pdf)
- 《中国县域统计年鉴 2025（县市卷）》有全国目录，涵盖 2,000 多个县级单位，目前未取得可逐行核对的全卷。取得原表后可按县级编码与现有数据合并，并单独统计每项指标的有效覆盖。县级居民收入由地方调查总队按样本条件决定是否发布。仅有城镇或农村收入的地区保留空缺。 [县市卷目录](https://data.oversea.cnki.net/trade/yearBook/single?id=N2026030251&zcode=Z022) · [国家统计局住户调查司答复](https://www.stats.gov.cn/hd/lyzx/zxgk/202503/t20250317_1959077.html)
- 全国估算为独立的 2023 年人均 GDP 模型图层。对 Yang Ye 发布的 500 米 GDP 栅格和 WorldPop R2025A 2023 年人口栅格按现行县界进行像元面积加权汇总，GDP 除以估算人口。覆盖中国大陆 2,847 个县级单元，金额为 2015 年不变价美元。GDP 源数据使用灯光、耕地、人口和国家总量分配产出，局地误差较大，适合观察区域格局。已核实的 2024 年县域统计可在独立图层查看。 [Yang Ye，GDP 栅格 CC BY 4.0](https://doi.org/10.5281/zenodo.23201003) · [WorldPop CC BY 4.0](https://doi.org/10.5258/SOTON/WP00845)
- 全国居民收入估算使用王晓等发表的 2024 年 1 公里全体居民人均可支配收入模型，按同年 WorldPop 估计人口与县域像元覆盖比例加权。覆盖大陆 2,827 个县级单元，单位为元。栅格至少覆盖 80% 的估计人口且有效人口至少 100 才列出。原研究部分县级训练值来自前一年推算和空间插值。与本图 382 条同年官方记录对照的平均绝对差约 2,264 元，其中可能有原模型的校准样本，仅作一致性检查。 [研究论文](https://doi.org/10.1038/s41597-026-07188-1) · [收入栅格第 9 版，CC BY 4.0](https://doi.org/10.6084/m9.figshare.30478925.v9) · [WorldPop，CC BY 4.0](https://doi.org/10.5258/SOTON/WP00845)

## 统计参考

- 面积按现代边界在 WGS84 椭球上计算，拟议省按下辖单元面积合计。面积可能受源边界粒度、岛屿、滨海及跨源差异影响。
- Vite 构建时将统计数据编入站点资源。展开统计时可直接读取，来源链接用于查阅原资料。
- 大陆省级现行区划的 2024 年末人口和现价 GDP 来自《中国统计年鉴 2025》，表 2-5 和 3-9，后者为年鉴发布时的初步核算值。[表 2-5](https://www.stats.gov.cn/sj/ndsj/2025/html/C02-05.jpg) · [表 3-9](https://www.stats.gov.cn/sj/ndsj/2025/html/C03-09.jpg)
- 北京 16 区的 2024 年常住人口和现价 GDP 来自《北京区域统计年鉴 2025》。分区 GDP 按年鉴发布时的初步核算口径，独立经开区数据未重复分摊。自定义范围的 GDP 仅汇总口径一致且已覆盖的单元。[常住人口表 2-1](https://hgk.tjj.beijing.gov.cn/2025qynj/qynj/zk/html/2-01.jpg) · [GDP 表 2-4](https://hgk.tjj.beijing.gov.cn/2025qynj/qynj/zk/html/2-04.jpg)
- 县级人口详情优先使用 2020 年第七次全国人口普查，缺项时使用已核实的官方常住人口，有较新官方数据时同时显示及标注年份。七普快照匹配城区或区县 2,830 个、地级 333 个。从 City Population（Thomas Brinkhoff）整理的 2020 年 11 月 1 日人口列按行政编码及名称匹配，少数撤县设市单元还可根据官方边界批复使用同边界前身，记录见 `data/census-successions.csv`。[国家统计局分县资料](https://www.stats.gov.cn/zs/tjwh/tjkw/tjzl/202302/t20230220_1913738.html) · [City Population 地级表](https://www.citypopulation.de/en/china/admin/) · [CC BY 3.0 使用条款](https://www.citypopulation.de/en/help/termsofuse/)
- 江苏分县表摘录 94 个现行单元中的可匹配行，按指标各有 93 条。开发区独立行未重复计入；两个 OCR 异常数值保留待核。南京、苏州、杭州、武汉、广州、深圳及部分区县有 2025 年公报记录，见 `data/statistics-reports.csv`。[《江宁统计年鉴》江苏分县表](https://www.jiangning.gov.cn/sjfb/tjnj/202511/P020251105401626891883.pdf)
- 没有完整同年同口径人口汇总的区域使用 WorldPop 2025 年 R2025A v1 约 1 km 人口网格。按像元和县域相交比例汇总，属于模型估计。覆盖不足时显示覆盖单元比例，完整覆盖才计算整体人口密度。自定义区域仅汇总同来源、同年和同货币 GDP，可显示部分覆盖。[WorldPop，CC BY 4.0](https://doi.org/10.5258/SOTON/WP00845)

## 几何检查

构建记录 WGS84 坐标、修复的无效面、覆盖校验、交叠、共边及无陆上邻接单元。动态边界取真共边，因此接点接触和水面相隔不构成陆上邻接。不同来源接缝及源图中少量重叠仍需逐段校核。对不满足 coverage simplification 条件的数据，按单个面保持几何有效性简化。着色和点选直接使用同一套县域几何。图层和数据版本的下载地址及校验和见 `data/source-inputs.json`。


`geometry-review.json` 逐对记录显示几何中不小于 0.1 km² 的叠置，并列出没有陆上共享边的单元。原始网格的叠置汇总仍见 `geometry-audit.json`。跨源岸线和海域接缝继续保留在核对清单中。可唯一按同名地点及县界匹配的 35 个县城标签采用 Natural Earth 城镇点，其余使用区划内部代表点。
