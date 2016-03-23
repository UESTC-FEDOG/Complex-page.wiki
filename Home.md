组件:日历和排行榜
要求的HTML如下
```html
	<section class="car">
		<div class="calendar">
			<h3>日历</h3>
			<ul class="date">
				<li><a href="">2016年</a></li>
				<li><a href="">四月</a></li>
				<li><a href="">标注日期</a></li>
				<li><a href="">返回今天</a></li>
			</ul>
			<table>
				<tbody>
					<tr>
						<td>一</td>
						<td>二</td>
						<td>三</td>
						<td>四</td>
						<td>五</td>
						<td>六</td>
						<td>日</td>
					</tr>
					<tr>
						<td></td>
						<td></td>
						<td></td>
						<td></td>
						<td class="festival">1<br><b>愚人节</b></td>
						<td class="weekend">2<br><b>廿五</b></td>
						<td class="weekend">3<br><b>廿六</b></td>
					</tr>
					<tr>
						<td>4<br><b>廿七</b></td>
						<td class="festival">5<br><b>清明</b></td>
						<td>6<br><b>廿九</b></td>
						<td>7<br><b>三月</b></td>
						<td class="data_mark">8<br><b>初二</b></td>
						<td class="data_mark weekend">9<br><b>初三</b></td>
						<td class="weekend">10<br><b>初四</b></td>
					</tr>
					<tr>
						<td>11<br><b>初五</b></td>
						<td class="data_mark">12<br><b>初六</b></td>
						<td>13<br><b>初七</b></td>
						<td>14<br><b>初八</b></td>
						<td>15<br><b>初九</b></td>
						<td class="weekend">16<br><b>初十</b></td>
						<td class="weekend">17<br><b>十一</b></td>
					</tr>
					<tr>
						<td>18<br><b>十二</b></td>
						<td class="data_mark">19<br><b>十三</b></td>
						<td>20<br><b>十四</b></td>
						<td>21<br><b>十五</b></td>
						<td>22<br><b>十六</b></td>
						<td class="weekend">23<br><b>十七</b></td>
						<td class="weekend">24<br><b>十八</b></td>
					</tr>
					<tr>
						<td>25<br><b>十九</b></td>
						<td>26<br><b>廿十</b></td>
						<td>27<br><b>廿一</b></td>
						<td>28<br><b>廿二</b></td>
						<td>29<br><b>廿三</b></td>
						<td class="weekend">30<br><b>廿四</b></td>
						<td></td>
					</tr>
				</tbody>
			</table>
		</div>
		<div class="rank">
			<h3>汽车行业品牌榜</h3>
			<table>
				<thead>
					<tr>
						<td>排名</td>
						<td>品牌</td>
						<td>搜索指数</td>
					</tr>
				</thead>
				<tbody>
					<tr>
						<td>1</td>
						<td>大众</td>
						<td>48912001<div><div></div></div></td>
					</tr>
					<tr>
						<td>2</td>
						<td>丰田</td>
						<td>29307333<div><div></div></div></td>
					</tr>
					<tr>
						<td>3</td>
						<td>奥迪</td>
						<td>23139070<div><div></div></div></td>
					</tr>
					<tr>
						<td>4</td>
						<td>本田</td>
						<td>22885564<div><div></div></div></td>
					</tr>
					<tr>
						<td>5</td>
						<td>福特</td>
						<td>22324792<div><div></div></div></td>
					</tr>
					<tr>
						<td>6</td>
						<td>宝马</td>
						<td>21444077<div><div></div></div></td>
					</tr>
					<tr>
						<td>7</td>
						<td>现代</td>
						<td>20114969<div><div></div></div></td>
					</tr>
					<tr>
						<td>8</td>
						<td>起亚</td>
						<td>19251689<div><div></div></div></td>
					</tr>
					<tr>
						<td>9</td>
						<td>奔驰</td>
						<td>19172837<div><div></div></div></td>
					</tr>
					<tr>
						<td>10</td>
						<td>别克</td>
						<td>18544027<div><div></div></div></td>
					</tr>
				</tbody>
			</table>
		</div>
	</section>
```