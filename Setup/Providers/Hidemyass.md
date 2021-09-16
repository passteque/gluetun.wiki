## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPNSP=hidemyass \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e COUNTRY=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPNSP=hidemyass
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - COUNTRY=Netherlands
```

## Required environment variables

- `VPNSP=hidemyass`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `COUNTRY`: Comma separated list of [countries](#Servers)
- `REGION`: Comma separated list of [regions](#Servers)
- `CITY`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAME`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Region | City | Hostname | TCP | UDP |
| --- | --- | --- | --- | --- | --- |
| Afghanistan |  | Kabul | af.hma.rocks | [x] | [x] |
| Aland Islands |  | Mariehamn | ax.hma.rocks | [x] | [x] |
| Albania |  | Tirana | al.hma.rocks | [x] | [x] |
| Algeria |  | Annaba | dz.hma.rocks | [x] | [x] |
| American Samoa |  | Pago Pago | as.hma.rocks | [x] | [x] |
| Andorra |  | Andorrala Vella | ad.hma.rocks | [x] | [x] |
| Angola |  | Luanda | ao.hma.rocks | [x] | [x] |
| Anguilla |  | The Valley | ai.hma.rocks | [x] | [x] |
| Antiguaand Barbuda |  | Saint John's | ag.hma.rocks | [x] | [x] |
| Argentina |  | Buenos Aires | ar.hma.rocks | [x] | [x] |
| Armenia |  | Tsaghkadzor | am.hma.rocks | [x] | [x] |
| Aruba |  | Palm Beach | aw.hma.rocks | [x] | [x] |
| Australia | New South Wales | Sydney | au.hma.rocks | [x] | [x] |
| Austria | Carinthia | Klagenfurt | at.hma.rocks | [x] | [x] |
| Azerbaijan |  | Qusar | az.hma.rocks | [x] | [x] |
| Bahamas |  | Freeport | bs.hma.rocks | [x] | [x] |
| Bahrain |  | Manama | bh.hma.rocks | [x] | [x] |
| Bangladesh |  | Dhaka | bd.hma.rocks | [x] | [x] |
| Barbados |  | Worthing | bb.hma.rocks | [x] | [x] |
| Belarus |  | Minsk | by.hma.rocks | [x] | [x] |
| Belgium |  | Brussels | be.hma.rocks | [x] | [x] |
| Belize |  | Belize City | bz.hma.rocks | [x] | [x] |
| Benin |  | Cotonou | bj.hma.rocks | [x] | [x] |
| Bermuda |  | Hamilton | bm.hma.rocks | [x] | [x] |
| Bhutan |  | Thimphu | bt.hma.rocks | [x] | [x] |
| Bolivia |  | Santa Cruz | bo.hma.rocks | [x] | [x] |
| Bosnia |  | Sarajevo | ba.hma.rocks | [x] | [x] |
| Botswana |  | Gaborone | bw.hma.rocks | [x] | [x] |
| Brazil |  | Joao Pessoa | br.hma.rocks | [x] | [x] |
| British Virgin Islands |  | Tortola | vg.hma.rocks | [x] | [x] |
| Brunei |  | Jerudong | bn.hma.rocks | [x] | [x] |
| Bulgaria |  | Sofia | bg.hma.rocks | [x] | [x] |
| Burkina Faso |  | Ouagadougou | bf.hma.rocks | [x] | [x] |
| Burundi |  | Bujumbura | bi.hma.rocks | [x] | [x] |
| Cambodia |  | Phnom Penh | kh.hma.rocks | [x] | [x] |
| Cameroon |  | Yaounde | cm.hma.rocks | [x] | [x] |
| Canada | British Columbia | Vancouver | ca.hma.rocks | [x] | [x] |
| Cape Verde |  | Cidade Velha | cv.hma.rocks | [x] | [x] |
| Cayman Islands |  | Spot Bay | ky.hma.rocks | [x] | [x] |
| Central African Republic |  | Bangassou | cf.hma.rocks | [x] | [x] |
| Chad |  | N'Djamena | td.hma.rocks | [x] | [x] |
| Chile |  | Santiago | cl.hma.rocks | [x] | [x] |
| China | Sichuan Sheng | Chengdu | cn.hma.rocks | [x] | [x] |
| Christmas Island |  | Flying Fish Cove | cx.hma.rocks | [x] | [x] |
| Cocos Islands |  | West Island | cc.hma.rocks | [x] | [x] |
| Colombia |  | San Andres | co.hma.rocks | [x] | [x] |
| Comoros |  | Ouani | km.hma.rocks | [x] | [x] |
| Congo |  | Kinshasa | cd.hma.rocks | [x] | [x] |
| Cook Islands |  | Avarua | ck.hma.rocks | [x] | [x] |
| Costa Rica |  | San Jose | cr.hma.rocks | [x] | [x] |
| Coted`Ivoire |  | Yamoussoukro | ci.hma.rocks | [x] | [x] |
| Croatia |  | Zagreb | hr.hma.rocks | [x] | [x] |
| Cuba |  | Havana | cu.hma.rocks | [x] | [x] |
| Cyprus |  | Limassol | cy.hma.rocks | [x] | [x] |
| Czech Republic |  | Prague | cz.hma.rocks | [x] | [x] |
| Denmark |  | Copenhagen | dk.hma.rocks | [x] | [x] |
| Dominica |  | Marigot | dm.hma.rocks | [x] | [x] |
| Dominican Republic |  | Punta Cana | do.hma.rocks | [x] | [x] |
| Ecuador |  | Quito | ec.hma.rocks | [x] | [x] |
| Egypt |  | Cairo | eg.hma.rocks | [x] | [x] |
| El Salvador |  | San Miguel | sv.hma.rocks | [x] | [x] |
| Equatorial Guinea |  | Malabo | gq.hma.rocks | [x] | [x] |
| Eritrea |  | Asmara | er.hma.rocks | [x] | [x] |
| Estonia |  | Tallinn | ee.hma.rocks | [x] | [x] |
| Ethiopia |  | Gondar | et.hma.rocks | [x] | [x] |
| Falkland Islands |  | Stanley | fk.hma.rocks | [x] | [x] |
| Faroe Islands |  | Torshavn | fo.hma.rocks | [x] | [x] |
| Fiji |  | Nadi | fj.hma.rocks | [x] | [x] |
| Finland |  | Helsinki | fi.hma.rocks | [x] | [x] |
| France |  | Paris | fr.hma.rocks | [x] | [x] |
| Gabon |  | Libreville | ga.hma.rocks | [x] | [x] |
| Gambia |  | Serekunda | gm.hma.rocks | [x] | [x] |
| Georgia |  | Tbilisi | ge.hma.rocks | [x] | [x] |
| Germany | Hesse | Frankfurt | de.hma.rocks | [x] | [x] |
| Ghana |  | Accra | gh.hma.rocks | [x] | [x] |
| Gibraltar |  | Catalan | gi.hma.rocks | [x] | [x] |
| Greece |  | Patras | gr.hma.rocks | [x] | [x] |
| Greenland |  | Ilulissat | gl.hma.rocks | [x] | [x] |
| Grenada |  | Saint George | gd.hma.rocks | [x] | [x] |
| Guadeloupe |  | Le Gosier | gp.hma.rocks | [x] | [x] |
| Guam |  | Tamuning | gu.hma.rocks | [x] | [x] |
| Guatemala |  | Guatemala City | gt.hma.rocks | [x] | [x] |
| Guinea-Bissau |  | Bissau | gw.hma.rocks | [x] | [x] |
| Guinea |  | Conakry | gn.hma.rocks | [x] | [x] |
| Guyana |  | Barima-Waini | gy.hma.rocks | [x] | [x] |
| Haiti |  | Cap-Haitien | ht.hma.rocks | [x] | [x] |
| Honduras |  | Tegucigalpa | hn.hma.rocks | [x] | [x] |
| Hungary |  | Budapest | hu.hma.rocks | [x] | [x] |
| Iceland |  | Reykjavik | is.hma.rocks | [x] | [x] |
| India | Maharashtra | Mumbai | in.hma.rocks | [x] | [x] |
| Indonesia |  | Jakarta | id.hma.rocks | [x] | [x] |
| Iran |  | Isfahan | ir.hma.rocks | [x] | [x] |
| Iraq |  | Baghdad | iq.hma.rocks | [x] | [x] |
| Ireland |  | Dublin | ie.hma.rocks | [x] | [x] |
| Israel |  | Petah Tikva | il.hma.rocks | [x] | [x] |
| Italy | Pordenone | Porcia | it.hma.rocks | [x] | [x] |
| Jamaica |  | Montego Bay | jm.hma.rocks | [x] | [x] |
| Japan |  | Tokyo | jp.hma.rocks | [x] | [x] |
| Jordan |  | Amman | jo.hma.rocks | [x] | [x] |
| Kazakhstan |  | Shymkent | kz.hma.rocks | [x] | [x] |
| Kenya |  | Nairobi | ke.hma.rocks | [x] | [x] |
| Kiribati |  | Umwa Village | ki.hma.rocks | [x] | [x] |
| Kuwait |  | Kuwait City | kw.hma.rocks | [x] | [x] |
| Kyrgyzstan |  | Bishkek | kg.hma.rocks | [x] | [x] |
| Laos |  | Thakhek | la.hma.rocks | [x] | [x] |
| Latvia |  | Riga | lv.hma.rocks | [x] | [x] |
| Lebanon |  | Beirut | lb.hma.rocks | [x] | [x] |
| Lesotho |  | Peka | ls.hma.rocks | [x] | [x] |
| Liberia |  | Monrovia | lr.hma.rocks | [x] | [x] |
| Libya |  | Ghadames | ly.hma.rocks | [x] | [x] |
| Liechtenstein |  | Vaduz | li.hma.rocks | [x] | [x] |
| Lithuania |  | Siauliai | lt.hma.rocks | [x] | [x] |
| Luxembourg |  |  | lu.hma.rocks | [x] | [x] |
| Macau |  | Macau | mo.hma.rocks | [x] | [x] |
| Macedonia |  | Skopje | mk.hma.rocks | [x] | [x] |
| Madagascar |  | Antsiranana | mg.hma.rocks | [x] | [x] |
| Malawi |  | Lilongwe | mw.hma.rocks | [x] | [x] |
| Malaysia |  | Kuala Lumpur | my.hma.rocks | [x] | [x] |
| Maldives |  | Male | mv.hma.rocks | [x] | [x] |
| Mali |  | Bamako | ml.hma.rocks | [x] | [x] |
| Malta |  | Cospicua | mt.hma.rocks | [x] | [x] |
| Mauritius |  | Port Louis | mu.hma.rocks | [x] | [x] |
| Mexico | Sinaloa | Mazatlan | mx.hma.rocks | [x] | [x] |
| Moldova |  | Chisinau | md.hma.rocks | [x] | [x] |
| Monaco |  | Monaco | mc.hma.rocks | [x] | [x] |
| Mongolia |  | Suhbaatar | mn.hma.rocks | [x] | [x] |
| Montenegro |  | Becici | me.hma.rocks | [x] | [x] |
| Montserrat |  | Plymouth | ms.hma.rocks | [x] | [x] |
| Morocco |  | Fes | ma.hma.rocks | [x] | [x] |
| Mozambique |  | Pemba | mz.hma.rocks | [x] | [x] |
| Myanmar |  | Yangon | mm.hma.rocks | [x] | [x] |
| Namibia |  | Windhoek | na.hma.rocks | [x] | [x] |
| Nauru |  | Anabar | nr.hma.rocks | [x] | [x] |
| Nepal |  | Janakpur | np.hma.rocks | [x] | [x] |
| Netherlands |  | Amsterdam | nl.hma.rocks | [x] | [x] |
| New Caledonia |  | Noumea | nc.hma.rocks | [x] | [x] |
| New Zealand |  | Auckland | nz.hma.rocks | [x] | [x] |
| Nicaragua |  | Managua | ni.hma.rocks | [x] | [x] |
| Niger |  | Niamey | ne.hma.rocks | [x] | [x] |
| Nigeria |  | Lagos | ng.hma.rocks | [x] | [x] |
| Niue |  | Alofi | nu.hma.rocks | [x] | [x] |
| Norfolk Island |  | Kingston | nf.hma.rocks | [x] | [x] |
| North Korea |  | Manpo | kp.hma.rocks | [x] | [x] |
| Norway |  | Oslo | no.hma.rocks | [x] | [x] |
| Oman |  | Salalah | om.hma.rocks | [x] | [x] |
| Pakistan |  | Karachi | pk.hma.rocks | [x] | [x] |
| Palau |  | Melekeok | pw.hma.rocks | [x] | [x] |
| Palestine |  | Bethlehem | ps.hma.rocks | [x] | [x] |
| Panama |  | Panama City | pa.hma.rocks | [x] | [x] |
| Papua New Guinea |  | Alotau | pg.hma.rocks | [x] | [x] |
| Paraguay |  | Boqueron | py.hma.rocks | [x] | [x] |
| Peru |  | Cusco | pe.hma.rocks | [x] | [x] |
| Philippines |  | Baguio | ph.hma.rocks | [x] | [x] |
| Pitcairn Islands |  | Adamstown | pn.hma.rocks | [x] | [x] |
| Poland |  | Warsaw | pl.hma.rocks | [x] | [x] |
| Portugal |  | Leiria | pt.hma.rocks | [x] | [x] |
| Puerto Rico |  | San Juan | pr.hma.rocks | [x] | [x] |
| Qatar |  | Doha | qa.hma.rocks | [x] | [x] |
| Republicof Djibouti |  | Djibouti | dj.hma.rocks | [x] | [x] |
| Republicof Singapore |  | Singapore | sg.hma.rocks | [x] | [x] |
| Republicofthe Congo |  | Brazzaville | cg.hma.rocks | [x] | [x] |
| Romania |  | Bucharest | ro.hma.rocks | [x] | [x] |
| Russia |  | Moscow | ru.hma.rocks | [x] | [x] |
| Rwanda |  | Kigali | rw.hma.rocks | [x] | [x] |
| Saint Helena |  | Tristan Da Cunha | sh.hma.rocks | [x] | [x] |
| Saint Kittsand Nevis |  | Basseterre | kn.hma.rocks | [x] | [x] |
| Saint Lucia |  | Gros Islet | lc.hma.rocks | [x] | [x] |
| Saint Pierreand Miquelon |  | Saint-Pierre | pm.hma.rocks | [x] | [x] |
| Saint Vincentandthe Grenadines |  | Kingstown | vc.hma.rocks | [x] | [x] |
| Samoa |  | Matatufu | ws.hma.rocks | [x] | [x] |
| San Marino |  | San Marino | sm.hma.rocks | [x] | [x] |
| Sao Tomeand Principe |  | Sao Tome | st.hma.rocks | [x] | [x] |
| Saudi Arabia |  | Riyadh | sa.hma.rocks | [x] | [x] |
| Senegal |  | Dakar | sn.hma.rocks | [x] | [x] |
| Serbia |  | Belgrade | rs.hma.rocks | [x] | [x] |
| Slovakia |  | Bratislava | sk.hma.rocks | [x] | [x] |
| Slovenia |  | Vrhnika | si.hma.rocks | [x] | [x] |
| Solomon Islands |  | Honiara | sb.hma.rocks | [x] | [x] |
| Somalia |  | Afgooye | so.hma.rocks | [x] | [x] |
| South Africa |  | Johannesburg | za.hma.rocks | [x] | [x] |
| South Korea |  | Seoul | kr.hma.rocks | [x] | [x] |
| Spain |  | Alicante | es.hma.rocks | [x] | [x] |
| Sri Lanka |  | Moratuwa | lk.hma.rocks | [x] | [x] |
| Sudan |  | Khartoum | sd.hma.rocks | [x] | [x] |
| Suriname |  | Paramaribo | sr.hma.rocks | [x] | [x] |
| Svalbardand Jan Mayen |  | Longyearbyen | sj.hma.rocks | [x] | [x] |
| Swaziland |  | Manzini | sz.hma.rocks | [x] | [x] |
| Sweden | Stockholm | Nacka | se.hma.rocks | [x] | [x] |
| Switzerland |  | Zurich | ch.hma.rocks | [x] | [x] |
| Syria |  | Ad Darah | sy.hma.rocks | [x] | [x] |
| Taiwan |  | Taipei | tw.hma.rocks | [x] | [x] |
| Tajikistan |  | Dushanbe | tj.hma.rocks | [x] | [x] |
| Tanzania |  | Arusha | tz.hma.rocks | [x] | [x] |
| Thailand |  | Bangkok | th.hma.rocks | [x] | [x] |
| Togo |  | Lome | tg.hma.rocks | [x] | [x] |
| Tokelau |  | Atafu | tk.hma.rocks | [x] | [x] |
| Tonga |  | Nukualofa | to.hma.rocks | [x] | [x] |
| Trinidadand Tobago |  | San Fernando | tt.hma.rocks | [x] | [x] |
| Tunisia |  | Mahdia | tn.hma.rocks | [x] | [x] |
| Turkey |  | Istanbul | tr.hma.rocks | [x] | [x] |
| Turkmenistan |  | Ashgabat | tm.hma.rocks | [x] | [x] |
| Turksand Caicos Islands |  | Balfour Town | tc.hma.rocks | [x] | [x] |
| Tuvalu |  | Vaitupu | tv.hma.rocks | [x] | [x] |
| UK |  | London | london.gb.hma.rocks | [x] | [x] |
| UK | Scotland | Glasgow | scotland.gb.hma.rocks | [x] | [x] |
| UK |  |  | gb.hma.rocks | [x] | [x] |
| USA | Alabama | Montgomery | al.us.hma.rocks | [x] | [x] |
| USA | Alaska | Anchorage | ak.us.hma.rocks | [x] | [x] |
| USA | Arizona | Phoenix | az.us.hma.rocks | [x] | [x] |
| USA | Arkansas | Magnolia | ar.us.hma.rocks | [x] | [x] |
| USA | California | Los Angeles | ca.us.hma.rocks | [x] | [x] |
| USA | Connecticut | Trumbull | ct.us.hma.rocks | [x] | [x] |
| USA | Delaware | Wilmington | de.us.hma.rocks | [x] | [x] |
| USA | Florida | Miami | fl.us.hma.rocks | [x] | [x] |
| USA | Georgia | Atlanta | ga.us.hma.rocks | [x] | [x] |
| USA | Hawaii | Honolulu | hi.us.hma.rocks | [x] | [x] |
| USA | Idaho | Idaho Falls | id.us.hma.rocks | [x] | [x] |
| USA | Illinois | Chicago | il.us.hma.rocks | [x] | [x] |
| USA | Indiana | South Bend | in.us.hma.rocks | [x] | [x] |
| USA | Iowa | Des Moines | ia.us.hma.rocks | [x] | [x] |
| USA | Kansas | Wichita | ks.us.hma.rocks | [x] | [x] |
| USA | Kentucky | Louisville | ky.us.hma.rocks | [x] | [x] |
| USA | Louisiana | New Orleans | la.us.hma.rocks | [x] | [x] |
| USA | Maine | Bath | me.us.hma.rocks | [x] | [x] |
| USA | Maryland | Baltimore | md.us.hma.rocks | [x] | [x] |
| USA | Massachusetts | Boston | ma.us.hma.rocks | [x] | [x] |
| USA | Michigan | Lansing | mi.us.hma.rocks | [x] | [x] |
| USA | Minnesota | Saint Paul | mn.us.hma.rocks | [x] | [x] |
| USA | Mississippi | Louisville | ms.us.hma.rocks | [x] | [x] |
| USA | Missouri | Kansas City | mo.us.hma.rocks | [x] | [x] |
| USA | Montana | Billings | mt.us.hma.rocks | [x] | [x] |
| USA | Nebraska | Omaha | ne.us.hma.rocks | [x] | [x] |
| USA | Nevada | Las Vegas | nv.us.hma.rocks | [x] | [x] |
| USA | New Hampshire | Bedford | nh.us.hma.rocks | [x] | [x] |
| USA | New York | Manhattan | ny.us.hma.rocks | [x] | [x] |
| USA | North Carolina | Asheville | nc.us.hma.rocks | [x] | [x] |
| USA | North Dakota | Grand Forks | nd.us.hma.rocks | [x] | [x] |
| USA | Ohio | Columbus | oh.us.hma.rocks | [x] | [x] |
| USA | Oklahoma | Oklahoma City | ok.us.hma.rocks | [x] | [x] |
| USA | Pennsylvania | Wilkes-Barre | pa.us.hma.rocks | [x] | [x] |
| USA | Rhode Island | Providence | ri.us.hma.rocks | [x] | [x] |
| USA | South Carolina | Columbia | sc.us.hma.rocks | [x] | [x] |
| USA | South Dakota | Sioux Falls | sd.us.hma.rocks | [x] | [x] |
| USA | Tennessee | Nashville | tn.us.hma.rocks | [x] | [x] |
| USA | Texas | Dallas | tx.us.hma.rocks | [x] | [x] |
| USA | Utah | Salt Lake City | ut.us.hma.rocks | [x] | [x] |
| USA | Vermont | Rutland | vt.us.hma.rocks | [x] | [x] |
| USA | Virginia | Ashburn | va.us.hma.rocks | [x] | [x] |
| USA | Washington | Seattle | wa.us.hma.rocks | [x] | [x] |
| USA | West Virginia | Philippi | wv.us.hma.rocks | [x] | [x] |
| USA | Wisconsin | Madison | wi.us.hma.rocks | [x] | [x] |
| USA | Wyoming | Cheyenne | wy.us.hma.rocks | [x] | [x] |
| USA |  |  | us.hma.rocks | [x] | [x] |
| Uganda |  | Kampala | ug.hma.rocks | [x] | [x] |
| Ukraine |  | Odessa | ua.hma.rocks | [x] | [x] |
| United Arab Emirates |  | Dubai | ae.hma.rocks | [x] | [x] |
| Uruguay |  | Montevideo | uy.hma.rocks | [x] | [x] |
| Uzbekistan |  | Samarkand | uz.hma.rocks | [x] | [x] |
| Vanuatu |  | Loltong | vu.hma.rocks | [x] | [x] |
| Vatican |  | Vatican City | va.hma.rocks | [x] | [x] |
| Venezuela |  | Caracas | ve.hma.rocks | [x] | [x] |
| Vietnam |  | Ho Chi Minh City | vn.hma.rocks | [x] | [x] |
| Yemen |  | Sanaa | ye.hma.rocks | [x] | [x] |
| Zambia |  | Lusaka | zm.hma.rocks | [x] | [x] |
| Zimbabwe |  | Harare | zw.hma.rocks | [x] | [x] |
