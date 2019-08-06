# 等额本息PMT
## 输入项    
### 基本信息
* 资产性质、设备价款、首付款比例、首付款、融资金额、币种、起租日、租金计算方法、起租方式、租期、租赁到期日、先付后付标志、租金收取频次
、每期租金还款日、最后一期结息日、是否存在租前期、年计算天数、资产余值
### 利率
   * 年利率类型、利率档次、基准年利率、利率浮动方式、利率浮动值、租息年利率  
### 放款
* 支持多次放款，计划放款时间、金额
### 纳税信息
   *  纳税税种、税务方案类型、本金利息税率、进项税率  
### 保证金、费用信息
   *  费用收取类型、时间、金额、税率  
   *  时间、金额、税率

### 数据项间逻辑控制
1. 融资金额=设备价款-首付款；首付款=设备价款*首付款比例 ；
2. 是否存在租前期为“否”时，必做起租方式：放款即起租、指定起租；
3. 租赁到期日=起租日+租期；
4. 期数=租期/租金收取频次,能整除；
5. 每期租金还款日，30、31号需要特殊处理；例如还款日选择31号，在2月、4月、6月、9月、11月要默认到该月份最后一天；
6. 最后一期结息日：租赁到期日、约定还款日；若起租日为15号，约定还款日为10号，则选择租赁到期日时，最后一期收租日为15号，若选择约定还款日，则最后一期到期日为10号；  
7. 年计算天数：360、365，选择不同期利率计算公式和利息计算公式不同，见计算过程  
8. 租息年利率：当租息年利率类型选择“固定利率”时，此为录入项，当租息年利率类型选择“浮动利率”时，为计算项，“浮动方式”为“百分比”时，租息年利率=基准年利率*（1±浮动值）；“浮动方式”为“绝对值（或小数）”时，租息年利率=基准年利率±浮动值  
### 输入举例：
<table border=0 cellpadding=0 cellspacing=0 width=705 style='border-collapse:
 collapse;table-layout:fixed;width:529pt'>
 <col width=72 span=2 style='width:54pt'>
 <col width=98 style='mso-width-source:userset;mso-width-alt:3136;width:74pt'>
 <col width=63 style='mso-width-source:userset;mso-width-alt:2016;width:47pt'>
 <col width=131 style='mso-width-source:userset;mso-width-alt:4192;width:98pt'>
 <col width=84 style='mso-width-source:userset;mso-width-alt:2688;width:63pt'>
 <col width=82 style='mso-width-source:userset;mso-width-alt:2624;width:62pt'>
 <col width=103 style='mso-width-source:userset;mso-width-alt:3296;width:77pt'>
 <tr height=19 style='height:14.25pt'>
  <td colspan=8 height=19 class=xl81 width=705 style='height:14.25pt;
  width:529pt'>基本要素<ruby><font class="font8"><rt class=font8></rt></font></ruby></td>
 </tr>
 <tr height=18 style='height:13.5pt'>
  <td height=18 class=xl75 style='height:13.5pt;border-top:none'>起租日</td>
  <td class=xl76 style='border-top:none;border-left:none'>2019/4/20</td>
  <td class=xl75 style='border-top:none;border-left:none'>计算年利率</td>
  <td class=xl77 style='border-top:none;border-left:none'>5.2250%</td>
  <td class=xl75 style='border-top:none;border-left:none'>租金收取频次(月)</td>
  <td class=xl70 align=right style='border-top:none;border-left:none'>3</td>
  <td class=xl66 width=82 style='border-top:none;border-left:none;width:62pt'>租赁本金</td>
  <td class=xl78 style='border-top:none;border-left:none'>200,000,000.00</td>
 </tr>
 <tr height=18 style='height:13.5pt'>
  <td height=18 class=xl66 width=72 style='height:13.5pt;border-top:none;
  width:54pt'>租期</td>
  <td class=xl67 width=72 style='border-top:none;border-left:none;width:54pt'>24</td>
  <td class=xl66 width=98 style='border-top:none;border-left:none;width:74pt'>年计算天数</td>
  <td class=xl67 width=63 style='border-top:none;border-left:none;width:47pt'>360</td>
  <td class=xl79 style='border-top:none;border-left:none'>租赁到期日</td>
  <td class=xl68 align=right style='border-top:none;border-left:none'>2021/4/20</td>
  <td class=xl66 width=82 style='border-top:none;border-left:none;width:62pt'>每期还款日</td>
  <td class=xl67 width=103 style='border-top:none;border-left:none;width:77pt'>10</td>
 </tr>
 <tr height=18 style='height:13.5pt'>
  <td height=18 class=xl66 width=72 style='height:13.5pt;border-top:none;
  width:54pt'>资产余值</td>
  <td class=xl72 align=right style='border-top:none;border-left:none'>0.00</td>
  <td class=xl66 width=98 style='border-top:none;border-left:none;width:74pt'>先付后付标志</td>
  <td class=xl71 width=63 style='border-top:none;border-left:none;width:47pt'>后付<ruby><font
  class="font8"><rt class=font8></rt></font></ruby></td>
  <td class=xl75 style='border-top:none;border-left:none'>税务方案类型</td>
  <td class=xl73 style='border-top:none;border-left:none'>直租<ruby><font
  class="font8"><rt class=font8></rt></font></ruby></td>
  <td class=xl80 style='border-top:none;border-left:none'>　</td>
  <td class=xl80 style='border-top:none;border-left:none'>　</td>
 </tr>
 <tr height=18 style='height:13.5pt'>
  <td height=18 class=xl75 style='height:13.5pt;border-top:none'>进项税税率</td>
  <td class=xl69 align=right style='border-top:none;border-left:none'>10%</td>
  <td class=xl74 style='border-top:none;border-left:none'>本金利息税率</td>
  <td class=xl69 align=right style='border-top:none;border-left:none'>13%</td>
  <td class=xl66 width=131 style='border-top:none;border-left:none;width:98pt'>手续费税率</td>
  <td class=xl69 align=right style='border-top:none;border-left:none'>13%</td>
  <td class=xl80 style='border-top:none;border-left:none'>　</td>
  <td class=xl80 style='border-top:none;border-left:none'>　</td>
 </tr>
</table>  
## 计算过程：
***
  
### 租金表： 
1. 约定    
  r = 计算年利率   
  t = 租期    
  p = 租金收取频次    
  pv = 租赁本金     
  fv = 资产余值    
  d = 年计算天数   
2. 计算【每期租金】 
  * 期利率(I)：     
    d = 360 时：   
      租息年利率/年还款次数      
      即  I = r/(12/p)   
    d = 365 时：   
      （1+年利率/360*365/12）^租金收取频次-1   
      即  I = <a href="https://www.codecogs.com/eqnedit.php?latex=(1&plus;r/360*365/12)^p-1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(1&plus;r/360*365/12)^p-1" title="(1+r/360*365/12)^p-1" /></a>    
  * 租赁期数(n)：   
    租期/租金收取频次     
    即  n = t/p  
  * 每期租金：    
    后付法：<img src="https://latex.codecogs.com/gif.latex?(pv-\frac{fv}{(1&plus;I)^n})*\frac{(1&plus;I)^n*I}{(1&plus;I)^n-1}" title="(pv-\frac{fv}{(1+I)^n})*\frac{(1+I)^n*I}{(1+I)^n-1}" />    
    先付法：<img src="https://latex.codecogs.com/gif.latex?(pv-\frac{fv}{(1&plus;I)^n})*\frac{(1&plus;I)^{n-1}*I}{(1&plus;I)^n-1}" title="(pv-\frac{fv}{(1+I)^n})*\frac{(1+I)^{n-1}*I}{(1+I)^n-1}" />    
3、根据【起租日】、【租期】、【租金收取频次】、【每期还款日】等确定【每个租金收取日】     
* 后付：     
第一期次收租日 = 【起租日】 + 一个【租金收取频次】的对应【每期还款日】的日期（可以不足一个收取频次）    
其他期次收租日 = 上一期收租日 + 一个【租金收取频次】     
若：最后一期结息日：租赁到期日     
最后一期收租日 = 【租赁到期日】     
若：最后一期结息日：约定还款日    
最后一期收租日 = 上一期收租日+一个【租金收取频次】    
* 先付：    
第一期次收取日 = 【起租日】    
第二期次收取日 = 上一期收取日 + 一个【租金收取频次】的对应【每期还款日】的日期（可以不足一个收取频次）    
其他期次收取日 = 上一期收取日 + 一个【租金收取频次】    
若：最后一期结息日：租赁到期日    
最后一期收租日 = 【租赁到期日】    
若：最后一期结息日：约定还款日    
最后一期收租日 = 上一期收租日+一个【租金收取频次】    
若收租日为节假日，可配置提前支付或延后支付        
    
4. 计算中间要素  
  * 公式：
    + 日利率(dr)  (r=计算年利率、d=年计算天数)    
      dr = r/d  
    + 每期本金余额    
      第一期本金余额 = 租赁本金 - 本期归还本金     
      其他期次本金余额 = 上期本金余额 - 本期归还本金    
    + 每期计息本金(b)    
      第一期计息本金 = 租赁本金 
      其他其次计息本金 = 上期本金余额  
    + 每期计息天数(days)   
    第一期计息天数 = 当期结息日 - 起租日  
    其他期计息天数 = 当期结息日 - 上期结息日  
5. 计算每期【本金】【利息】    
  * 首先判断当期是否整期 
    满一个还款周期（租金收取频次）即为整期，否则为非整期 
  * 整期时：   
    利息（期利率方式）= b*I    
  * 非整期时：   
    利息（日利率方式）= b\*dr\*days   
  * 本金 = 租金 - 利息   
  * 先付时第一期利息为0，其他与以上规则相同
  * 不排除个别情况下，不区分是否整期，统一按照期利率计算 
6. 最后一期特殊计算   
  * 整期时：  
    最后一期本金 = 上期本金余额-资产余值  
    以保证：本金合计 = 租赁本金-资产余值  
    最后一期利息 = 租金 - 本金  
  * 非整期时：  
    最后一期本金 = 上期本金余额-资产余值   
    最后一期利息 = 计息本金\*日利率\*计息天数  
    最后一期租金 = 本金 + 利息  
### 现金流：
1. 获取整个租赁业务生命周期中每笔资金流动：  

顺序 | 资金变动日期 |  资金变动金额  | 资金流向
-|-|-|-
1 | 放款日 | 放款金额/租赁本金 | 流出
2 | 手续费收取日 | 手续费金额 | 流入
3 | 保证金收取日 | 保证金金额 | 流入
4 | 租金收取日 | 租金金额 | 流入
... | ...| ...| ...
n | 保证金退还日/租赁到期日 | 保证金金额 | 流出
n+1 | 留购价款收取日/租赁到期日 | 留购价款 | 流入
n+2 | 最后一期收租日 | 资产余值(若有） | 流入 |
2. 计算税额、不含税金额
* 需要计算的包括：本金、利息、手续费、租赁本金等     
* 含税金额 即 租金表计算结果或录入金额 
* 公式：   
  税额 = 含税金额 / (1+税率) * 税率  
  不含税金额 = 含税金额 - 税额
### 内部收益率：
* XIRR计算模型  
  函数XIRR 与净现值函数 XNPV 密切相关。函数 XIRR 是使 XNPV 等于 0 的比率。即  
  <img src="https://latex.codecogs.com/gif.latex?0=\sum_{i=1}^{N}\frac{P_i}{(1&plus;rate)^\frac{(d_i-d_1)}{365}}" 
  title="0=\sum_{i=1}^{N}\frac{P_i}{(1+rate)^\frac{(d_i-d_1)}{365}}" />   
  式中：<img src="https://latex.codecogs.com/gif.latex?d_i" title="d_i" /> = 第 i 个或最后一个支付日期，<img src="https://latex.codecogs.com/gif.latex?d_1" title="d_1" /> = 第 0 个支付日期。  
  <img src="https://latex.codecogs.com/gif.latex?P_i" title="P_i" /> = 第 i 个或最后一个现金流量对应的金额。  
  XIRR = rate。  
* IRR计算模型  
  函数IRR 与函数 NPV 密切相关， IRR是使NPV函数等于零时的比率乘以年还款次数的值。  
  <img src="https://latex.codecogs.com/gif.latex?0=\sum_{i=0}^{n}\frac{values_i}{(1&plus;rate)^i}" 
  title="0=\sum_{i=0}^{n}\frac{values_i}{(1+rate)^i}" />  
  <img src="https://latex.codecogs.com/gif.latex?values_i" title="values_i" /> = 第 i 个或最后一个现金流量对应的金额。  
  IRR = rate*年还款次数。   
  年还款次数 = 12/租金收取频次  
* 计算IRR的现金流与XIRR的现金流相同 
* 使用含税现金流和不含税现金流分别计算含税收益率和不含税收益率 
## 输出
1. 支持租金表的导出；
2. 支持租金表的调整；
3.页面主要输出租金表、现金流、收益率；计算辅助项可以隐藏在后台
## 输出举例：
<table>
 <tr height=21 style='height:15.75pt'>
  <td colspan=10 height=21 class=xl95 style='height:15.75pt'>租金计划表</td>
  <td colspan=3 class=xl68 style='border-left:none'>保证金、费用、名义货价<ruby><font
  class="font8"><rt class=font8></rt></font></ruby></td>
  <td colspan=5 class=xl68 style='border-left:none'>收益率</td>
 </tr>
 <tr height=37 style='height:27.75pt'>
  <td rowspan=2 height=75 class=xl96 width=82 style='height:56.25pt;border-top:
  none;width:62pt'>期数</td>
  <td rowspan=2 class=xl96 width=110 style='border-top:none;width:83pt'>支付日</td>
  <td rowspan=2 class=xl96 width=105 style='border-top:none;width:79pt'>当期租金</td>
  <td colspan=2 class=xl96 width=218 style='border-left:none;width:163pt'>当期含税租金</td>
  <td rowspan=2 class=xl96 width=115 style='border-top:none;width:86pt'>剩余本金</td>
  <td colspan=2 class=xl96 width=219 style='border-left:none;width:164pt'>不含税租金</td>
  <td colspan=2 class=xl96 width=216 style='border-left:none;width:162pt'>增值税</td>
  <td rowspan=2 class=xl97 width=95 style='border-top:none;width:71pt'>手续费</td>
  <td rowspan=2 class=xl97 width=102 style='border-top:none;width:77pt'>保证金<ruby><font
  class="font8"><rt class=font8></rt></font></ruby></td>
  <td rowspan=2 class=xl97 width=72 style='border-top:none;width:54pt'>留购价款<ruby><font
  class="font8"><rt class=font8></rt></font></ruby></td>
  <td class=xl97 width=98 style='border-top:none;border-left:none;width:74pt'>XIRR</td>
  <td class=xl97 width=112 style='border-top:none;border-left:none;width:84pt'>IRR<ruby><font
  class="font8"><rt class=font8></rt></font></ruby></td>
  <td class=xl98 width=113 style='border-top:none;border-left:none;width:85pt'>XIRR（不含税）</td>
  <td class=xl98 width=121 style='border-top:none;border-left:none;width:91pt'>IRR（不含税）</td>
  <td class=xl98 width=107 style='border-top:none;border-left:none;width:80pt'>会计IRR</td>
 </tr>
 <tr height=38 style='mso-height-source:userset;height:28.5pt'>
  <td height=38 class=xl96 width=99 style='height:28.5pt;border-top:none;
  border-left:none;width:74pt'>本金</td>
  <td class=xl96 width=119 style='border-top:none;border-left:none;width:89pt'>利息</td>
  <td class=xl96 width=116 style='border-top:none;border-left:none;width:87pt'>不含税本金</td>
  <td class=xl96 width=103 style='border-top:none;border-left:none;width:77pt'>不含税利息</td>
  <td class=xl96 width=95 style='border-top:none;border-left:none;width:71pt'>本金增值税</td>
  <td class=xl96 width=121 style='border-top:none;border-left:none;width:91pt'>利息增值税</td>
  <td class=xl99 width=98 style='border-top:none;border-left:none;width:74pt'>9.3985%</td>
  <td class=xl100 width=112 style='border-top:none;border-left:none;width:84pt'>9.1375%</td>
  <td class=xl101 align=right width=113 style='border-top:none;border-left:
  none;width:85pt'>6.1330%</td>
  <td class=xl101 align=right width=121 style='border-top:none;border-left:
  none;width:91pt'>6.0550%</td>
  <td class=xl101 align=right width=107 style='border-top:none;border-left:
  none;width:80pt'>5.2782%</td>
 </tr>
 <tr height=19 style='height:14.25pt'>
  <td height=19 class=xl102 width=82 style='height:14.25pt;width:62pt'>起租日</td>
  <td class=xl103 width=110 style='border-left:none;width:83pt'>2019/04/20</td>
  <td class=xl102 width=105 style='border-left:none;width:79pt'>　</td>
  <td class=xl102 width=99 style='border-left:none;width:74pt'>　</td>
  <td class=xl102 width=119 style='border-left:none;width:89pt'>　</td>
  <td class=xl104 style='border-left:none'>200,000,000.00</td>
  <td class=xl102 width=116 style='border-left:none;width:87pt'>　</td>
  <td class=xl102 width=103 style='border-left:none;width:77pt'>　</td>
  <td class=xl102 width=95 style='border-left:none;width:71pt'>　</td>
  <td class=xl105 width=121 style='border-left:none;width:91pt'>　</td>
  <td class=xl77>　</td>
  <td class=xl77 style='border-left:none'>　</td>
  <td class=xl106 style='border-left:none'>　</td>
  <td class=xl107 align=right>-200,000,000.00</td>
  <td class=xl107 align=right style='border-left:none'>-200,000,000.00</td>
  <td class=xl107 align=right style='border-left:none'>-181,818,181.82</td>
  <td class=xl107 align=right style='border-left:none'>-181,818,181.82</td>
  <td class=xl107 align=right style='border-left:none'>-200,000,000.00</td>
 </tr>
 <tr height=19 style='height:14.25pt'>
  <td height=19 class=xl108 width=82 style='height:14.25pt;border-top:none;
  width:62pt'>　</td>
  <td class=xl103 width=110 style='border-left:none;width:83pt'>2019/04/20</td>
  <td class=xl108 width=105 style='border-top:none;border-left:none;width:79pt'>　</td>
  <td class=xl108 width=99 style='border-top:none;border-left:none;width:74pt'>　</td>
  <td class=xl108 width=119 style='border-top:none;border-left:none;width:89pt'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl108 width=116 style='border-top:none;border-left:none;width:87pt'>　</td>
  <td class=xl108 width=103 style='border-top:none;border-left:none;width:77pt'>　</td>
  <td class=xl108 width=95 style='border-top:none;border-left:none;width:71pt'>　</td>
  <td class=xl110 width=121 style='border-top:none;border-left:none;width:91pt'>　</td>
  <td class=xl88 align=right style='border-top:none'>4,000,000.00</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>4,000,000.00</td>
  <td class=xl107 align=right style='border-left:none'>4,000,000.00</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>3,539,823.01</td>
  <td class=xl107 align=right style='border-left:none'>3,539,823.01</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>0.00</td>
 </tr>
 <tr height=19 style='height:14.25pt'>
  <td height=19 class=xl108 width=82 style='height:14.25pt;border-top:none;
  width:62pt'>　</td>
  <td class=xl103 width=110 style='border-left:none;width:83pt'>2019/04/20</td>
  <td class=xl108 width=105 style='border-top:none;border-left:none;width:79pt'>　</td>
  <td class=xl108 width=99 style='border-top:none;border-left:none;width:74pt'>　</td>
  <td class=xl108 width=119 style='border-top:none;border-left:none;width:89pt'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl108 width=116 style='border-top:none;border-left:none;width:87pt'>　</td>
  <td class=xl108 width=103 style='border-top:none;border-left:none;width:77pt'>　</td>
  <td class=xl108 width=95 style='border-top:none;border-left:none;width:71pt'>　</td>
  <td class=xl110 width=121 style='border-top:none;border-left:none;width:91pt'>　</td>
  <td class=xl88 style='border-top:none'>　</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>24,400,000.00</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>24,400,000.00</td>
  <td class=xl107 align=right style='border-left:none'>24,400,000.00</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>24,400,000.00</td>
  <td class=xl107 align=right style='border-left:none'>24,400,000.00</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>0.00</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>1</td>
  <td class=xl103 width=110 style='border-left:none;width:83pt'>2019/07/10</td>
  <td class=xl109 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl109 style='border-top:none;border-left:none'>24,140,527.23</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,351,250.00</td>
  <td class=xl109 style='border-top:none;border-left:none'>175,859,472.77</td>
  <td class=xl109 style='border-top:none;border-left:none'>21,363,298.43</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,080,752.21</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,777,228.80</td>
  <td class=xl112 style='border-top:none;border-left:none'>270,497.79</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>25,966,560.82</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.64
  </td>
  <td class=xl107 align=right style='border-left:none'>23,135,001.09</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>26,187,092.30</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>2</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2019/10/10</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl115 style='border-top:none;border-left:none'>24,194,612.87</td>
  <td class=xl115 style='border-top:none;border-left:none'>2,297,164.36</td>
  <td class=xl109 style='border-top:none;border-left:none'>151,664,859.90</td>
  <td class=xl109 style='border-top:none;border-left:none'>21,411,161.83</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,032,888.81</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,783,451.04</td>
  <td class=xl112 style='border-top:none;border-left:none'>264,275.55</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>25,388,128.53</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.64
  </td>
  <td class=xl107 align=right style='border-left:none'>22,792,187.40</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>25,848,508.38</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>3</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2020/01/10</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl115 style='border-top:none;border-left:none'>24,510,655.00</td>
  <td class=xl115 style='border-top:none;border-left:none'>1,981,122.23</td>
  <td class=xl109 style='border-top:none;border-left:none'>127,154,204.90</td>
  <td class=xl109 style='border-top:none;border-left:none'>21,690,845.13</td>
  <td class=xl109 style='border-top:none;border-left:none'>1,753,205.51</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,819,809.87</td>
  <td class=xl112 style='border-top:none;border-left:none'>227,916.72</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>24,822,581.42</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.64
  </td>
  <td class=xl107 align=right style='border-left:none'>22,454,453.51</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>25,514,302.16</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>4</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2020/04/10</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl115 style='border-top:none;border-left:none'>24,830,825.43</td>
  <td class=xl115 style='border-top:none;border-left:none'>1,660,951.80</td>
  <td class=xl109 style='border-top:none;border-left:none'>102,323,379.47</td>
  <td class=xl109 style='border-top:none;border-left:none'>21,974,181.80</td>
  <td class=xl109 style='border-top:none;border-left:none'>1,469,868.85</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,856,643.63</td>
  <td class=xl112 style='border-top:none;border-left:none'>191,082.95</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>24,269,632.47</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.65
  </td>
  <td class=xl107 align=right style='border-left:none'>22,121,724.16</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>25,184,417.02</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>5</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2020/07/10</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl115 style='border-top:none;border-left:none'>25,155,178.09</td>
  <td class=xl115 style='border-top:none;border-left:none'>1,336,599.14</td>
  <td class=xl109 style='border-top:none;border-left:none'>77,168,201.38</td>
  <td class=xl109 style='border-top:none;border-left:none'>22,261,219.55</td>
  <td class=xl109 style='border-top:none;border-left:none'>1,182,831.10</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,893,958.54</td>
  <td class=xl112 style='border-top:none;border-left:none'>153,768.04</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>23,729,001.03</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.65
  </td>
  <td class=xl107 align=right style='border-left:none'>21,793,925.18</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>24,858,797.11</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>6</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2020/10/10</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl115 style='border-top:none;border-left:none'>25,483,767.60</td>
  <td class=xl115 style='border-top:none;border-left:none'>1,008,009.63</td>
  <td class=xl109 style='border-top:none;border-left:none'>51,684,433.78</td>
  <td class=xl109 style='border-top:none;border-left:none'>22,552,006.73</td>
  <td class=xl109 style='border-top:none;border-left:none'>892,043.92</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,931,760.87</td>
  <td class=xl112 style='border-top:none;border-left:none'>115,965.71</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>23,200,412.72</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.65
  </td>
  <td class=xl107 align=right style='border-left:none'>21,470,983.51</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>24,537,387.28</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>7</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2021/01/10</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,491,777.23</td>
  <td class=xl115 style='border-top:none;border-left:none'>25,816,649.31</td>
  <td class=xl115 style='border-top:none;border-left:none'>675,127.92</td>
  <td class=xl109 style='border-top:none;border-left:none'>25,867,784.47</td>
  <td class=xl109 style='border-top:none;border-left:none'>22,846,592.31</td>
  <td class=xl109 style='border-top:none;border-left:none'>597,458.34</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,970,057.00</td>
  <td class=xl112 style='border-top:none;border-left:none'>77,669.58</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,491,777.23</td>
  <td class=xl107 align=right style='border-left:none'>22,683,599.27</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,444,050.65
  </td>
  <td class=xl107 align=right style='border-left:none'>21,152,827.17</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>24,220,133.09</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>8</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2021/04/20</td>
  <td class=xl115 style='border-top:none;border-left:none'>26,243,226.62</td>
  <td class=xl115 style='border-top:none;border-left:none'>25,867,784.47</td>
  <td class=xl115 style='border-top:none;border-left:none'>375,442.15</td>
  <td class=xl109 style='border-top:none;border-left:none'>0.00</td>
  <td class=xl116 style='border-top:none;border-left:none'>22,891,844.66 </td>
  <td class=xl109 style='border-top:none;border-left:none'>332,249.69</td>
  <td class=xl109 style='border-top:none;border-left:none'>2,975,939.81</td>
  <td class=xl112 style='border-top:none;border-left:none'>43,192.46</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>26,243,226.62</td>
  <td class=xl107 align=right style='border-left:none'>21,915,292.71</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>23,224,094.35
  </td>
  <td class=xl107 align=right style='border-left:none'>20,609,651.55</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>23,648,461.52</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>　</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2021/04/20</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl112 style='border-top:none;border-left:none'>　</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>-24,400,000.00</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none'>-24,400,000.00</td>
  <td class=xl107 align=right style='border-left:none'>-20,376,044.07</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>-24,400,000.00
  </td>
  <td class=xl107 align=right style='border-left:none'>-21,653,180.11</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>0.00</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>　</td>
  <td class=xl114 width=110 style='border-top:none;border-left:none;width:83pt'>2021/04/20</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl112 style='border-top:none;border-left:none'>　</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl117 align=right style='border-top:none;border-left:none'>1,000.00</td>
  <td class=xl88 align=right style='border-top:none'>1,000.00</td>
  <td class=xl107 align=right style='border-left:none'>835.08</td>
  <td class=xl113 align=right style='border-top:none;border-left:none'>884.96 </td>
  <td class=xl107 align=right style='border-left:none'>785.34</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>901.13</td>
 </tr>
 <tr height=26 style='mso-height-source:userset;height:20.1pt'>
  <td height=26 class=xl108 width=82 style='height:20.1pt;border-top:none;
  width:62pt'>合计</td>
  <td class=xl108 width=110 style='border-top:none;border-left:none;width:83pt'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>211,685,667.23</td>
  <td class=xl109 style='border-top:none;border-left:none'>200,000,000.00</td>
  <td class=xl109 style='border-top:none;border-left:none'>11,685,667.23</td>
  <td class=xl109 style='border-top:none;border-left:none'>　</td>
  <td class=xl109 style='border-top:none;border-left:none'>176,991,150.44</td>
  <td class=xl109 style='border-top:none;border-left:none'>10,341,298.43</td>
  <td class=xl109 style='border-top:none;border-left:none'>23,008,849.56</td>
  <td class=xl109 style='border-top:none;border-left:none'>1,344,368.80</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl71 style='border-top:none;border-left:none'>　</td>
  <td class=xl111 style='border-top:none;border-left:none'>　</td>
  <td class=xl71 style='border-top:none'>　</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>0.00</td>
  <td class=xl88 style='border-top:none;border-left:none'>　</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>0.00</td>
  <td class=xl88 align=right style='border-top:none;border-left:none'>0.00</td>
 </tr>
</table>