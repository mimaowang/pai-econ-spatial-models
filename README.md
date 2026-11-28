# Urban, Regional, and Spatial Development Models for pAI-Econ

[中文说明](#中文说明)

These twelve model cards give applied economists a starting point for studying where people live, work, and produce. Each card explains when to use a model, gives the conditions needed to solve it, and links to the original research. The cards extend the model library in [pAI-Econ-claude](https://github.com/maxwell2732/pAI-Econ-claude).

A new rail line might change the price of living near work. It might also change how often job seekers can reach employers. Start with the Alonso–Muth–Mills card for rents and the spatial job-search card for access to jobs. The difference in the questions determines which decision to model.

## Model index

### Urban and regional economics

| Model | Research question |
|---|---|
| [Alonso–Muth–Mills monocentric city](model_library/urban_and_regional/alonso-muth-mills-monocentric-city.md) | How do commuting costs shape rents and density across a city? |
| [Rosen–Roback spatial equilibrium](model_library/urban_and_regional/rosen-roback-spatial-equilibrium.md) | Who gains from better jobs or amenities in a city? |
| [Tiebout sorting and local public goods](model_library/urban_and_regional/tiebout-local-public-goods.md) | How do schools, taxes, and services affect where households live? |
| [Rosen hedonic prices](model_library/urban_and_regional/rosen-hedonic-prices.md) | What can home prices tell us about willingness to pay for a housing or neighborhood attribute? |
| [Fujita–Ogawa employment centers](model_library/urban_and_regional/fujita-ogawa-employment-centers.md) | What makes jobs concentrate in one center or several? |
| [Krugman–Helpman two-region agglomeration](model_library/urban_and_regional/krugman-helpman-two-region-agglomeration.md) | How do market access and housing costs affect where firms and workers locate? |

### Spatial development economics

| Model | Research question |
|---|---|
| [Harris–Todaro rural–urban migration](model_library/spatial_development/harris-todaro-rural-urban-migration.md) | Why do rural workers move to a city where formal jobs are scarce? |
| [Farm households, land rights, and migration](model_library/spatial_development/farm-household-land-and-migration.md) | Does being able to keep or rent out farmland change who migrates? |
| [Spatial mismatch and job search](model_library/spatial_development/spatial-mismatch-job-search.md) | How does living far from employers affect the chance of finding work? |
| [Von Thünen agricultural location](model_library/spatial_development/von-thunen-agricultural-location.md) | How does distance to a market change which crops farmers grow? |
| [Migrant networks and moving costs](model_library/spatial_development/migrant-networks-endogenous-moving-costs.md) | How do earlier migrants shape the routes and costs faced by later migrants? |
| [Household migration and village risk sharing](model_library/spatial_development/household-migration-risk-sharing.md) | How does working elsewhere affect household risk and mutual insurance at home? |

## Install in pAI-Econ

1. Put this extension beside your pAI-Econ-claude checkout. Copy `urban_and_regional/` and `spatial_development/` from this extension's `model_library/` into the checkout's `model_library/`.
2. From the pAI-Econ-claude root, apply the patch below. It adds both directories to the canonical model-matching step and its coverage review. Use the actual path to the patch if your copy has a different directory name.

   ```sh
   git apply ../pai-econ-spatial-models/enable-spatial-models.patch
   ```

3. Start the usual pAI-Econ workflow with your research question. At the model-matching step, ask which assumption you would need to change and what prediction would follow.

Installation was tested on upstream revisions [b5adc5d](https://github.com/maxwell2732/pAI-Econ-claude/commit/b5adc5d175e4edfdc3a3a3d566b8191b37580834) and [e34c14b](https://github.com/maxwell2732/pAI-Econ-claude/commit/e34c14b8b0e40c119c39671690e27897577eb5fe). In a customized workflow, point canonical model matching to the two folders directly.

## Sources and license

The cards cite the original research and identify simplified formulations where applicable. Cite the relevant original work when using a model in a paper.

The extension uses the [MIT License](LICENSE) and retains the upstream copyright notices. The card format and model-matching workflow come from [pAI-Econ-claude](https://github.com/maxwell2732/pAI-Econ-claude).

---

## 中文说明

这套模型卡为研究居住、就业和生产区位的应用经济学者提供 12 个建模起点。每张卡都说明模型适合回答什么问题，列出求解所需的条件，并附原始文献。这些卡可直接加入 [pAI-Econ-claude](https://github.com/maxwell2732/pAI-Econ-claude) 的模型库。

比如，一条新铁路可能改变就业中心附近的租金，也可能让求职者更容易接触雇主。要解释租金，先看 Alonso–Muth–Mills 单中心城市模型。要解释求职者是否更容易找到工作，先看空间求职模型。

### 城市与区域经济学

| 模型 | 可以研究的问题 |
|---|---|
| [Alonso–Muth–Mills 单中心城市](model_library/urban_and_regional/alonso-muth-mills-monocentric-city.md) | 通勤成本怎样影响城市各处的地租和居住密度？ |
| [Rosen–Roback 城际空间均衡](model_library/urban_and_regional/rosen-roback-spatial-equilibrium.md) | 就业机会增多或环境改善后，工资、地租和迁入人口怎样调整？ |
| [Tiebout 地方公共品与居民择居](model_library/urban_and_regional/tiebout-local-public-goods.md) | 学区、税负和公共服务怎样影响家庭住在哪里？ |
| [Rosen 特征价格](model_library/urban_and_regional/rosen-hedonic-prices.md) | 房价差异能告诉我们，家庭愿意为更好的居住条件多付多少钱吗？ |
| [Fujita–Ogawa 就业中心形成](model_library/urban_and_regional/fujita-ogawa-employment-centers.md) | 什么条件下就业会集中在一个中心，什么条件下会形成多个中心？ |
| [Krugman–Helpman 两地区集聚](model_library/urban_and_regional/krugman-helpman-two-region-agglomeration.md) | 市场可达性和住房成本怎样影响企业和劳动者在两地的分布？ |

### 空间发展经济学

| 模型 | 可以研究的问题 |
|---|---|
| [Harris–Todaro 城乡迁移](model_library/spatial_development/harris-todaro-rural-urban-migration.md) | 城市正式岗位有限时，农村劳动者为什么仍愿意进城？ |
| [农户土地权利与外出务工](model_library/spatial_development/farm-household-land-and-migration.md) | 能否保住或出租农地，会改变家庭中谁外出务工吗？ |
| [空间错配与求职搜寻](model_library/spatial_development/spatial-mismatch-job-search.md) | 住得离雇主较远会怎样影响找到工作的机会？ |
| [冯·杜能农业区位](model_library/spatial_development/von-thunen-agricultural-location.md) | 离市场的距离怎样影响农户种什么？ |
| [同乡网络与内生迁移成本](model_library/spatial_development/migrant-networks-endogenous-moving-costs.md) | 先迁出的人怎样影响后来者去哪里、要花多少成本？ |
| [家庭迁移与村庄风险分担](model_library/spatial_development/household-migration-risk-sharing.md) | 家庭成员在外地工作后，家庭收入风险和村庄互助会怎样变化？ |

### 安装到 pAI-Econ

1. 将本扩展与 pAI-Econ-claude 放在同一目录下。把本扩展 `model_library/` 里的 `urban_and_regional/` 和 `spatial_development/` 两个文件夹复制到 pAI-Econ-claude 的 `model_library/`。
2. 在 pAI-Econ-claude 根目录应用下面的补丁。两个目录就会进入经典模型匹配和覆盖检查。扩展目录名不同时，使用补丁的实际路径。

   ```sh
   git apply ../pai-econ-spatial-models/enable-spatial-models.patch
   ```

3. 用平常的方式启动 pAI-Econ，输入研究问题。在模型匹配时，可以请它说明要改动哪一项假设，以及改动后会得到什么预测。

安装已在上游的 [b5adc5d](https://github.com/maxwell2732/pAI-Econ-claude/commit/b5adc5d175e4edfdc3a3a3d566b8191b37580834) 和 [e34c14b](https://github.com/maxwell2732/pAI-Econ-claude/commit/e34c14b8b0e40c119c39671690e27897577eb5fe) 两个版本上验证。自定义工作流也可以直接在模型匹配时指向这两个目录。

### 文献与许可

卡片列出原始文献，并注明为方便建模而采用的简化。论文采用相关模型时，请引用相应的原始研究。

本扩展采用 [MIT 许可证](LICENSE)，保留上游版权声明。卡片结构与模型匹配流程源自 [pAI-Econ-claude](https://github.com/maxwell2732/pAI-Econ-claude)。
