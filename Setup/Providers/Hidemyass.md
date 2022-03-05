## TLDR

```sh
docker run -it --rm --cap-add=NET_ADMIN -e VPN_SERVICE_PROVIDER=hidemyass \
-e OPENVPN_USER=abc -e OPENVPN_PASSWORD=abc \
-e SERVER_COUNTRIES=Netherlands qmcgaw/gluetun
```

```yml
version: "3"
services:
  gluetun:
    image: qmcgaw/gluetun
    cap_add:
      - NET_ADMIN
    environment:
      - VPN_SERVICE_PROVIDER=hidemyass
      - OPENVPN_USER=abc
      - OPENVPN_PASSWORD=abc
      - SERVER_COUNTRIES=Netherlands
```

## Required environment variables

- `VPN_SERVICE_PROVIDER=hidemyass`
- `OPENVPN_USER`
- `OPENVPN_PASSWORD`

## Optional environment variables

- `SERVER_COUNTRIES`: Comma separated list of [countries](#Servers)
- `SERVER_REGIONS`: Comma separated list of [regions](#Servers)
- `SERVER_CITIES`: Comma separated list of [cities](#Servers)
- `SERVER_HOSTNAMES`: Comma separated list of [server hostnames](#Servers)

## Servers

⚠️ this information may become outdated, see [Outdated servers](Outdated-servers)

| Country | Region | City | Hostname | TCP | UDP |
| --- | --- | --- | --- | --- | --- |
| Afghanistan |  | Kabul | `af.hma.rocks` | ✅ | ✅ |
| Aland Islands |  | Mariehamn | `ax.hma.rocks` | ✅ | ✅ |
| Albania |  | Tirana | `al.hma.rocks` | ✅ | ✅ |
| Algeria |  | Annaba | `dz.hma.rocks` | ✅ | ✅ |
| American Samoa |  | Pago Pago | `as.hma.rocks` | ✅ | ✅ |
| Andorra |  | Andorrala Vella | `ad.hma.rocks` | ✅ | ✅ |
| Angola |  | Luanda | `ao.hma.rocks` | ✅ | ✅ |
| Anguilla |  | The Valley | `ai.hma.rocks` | ✅ | ✅ |
| Antiguaand Barbuda |  | Saint John's | `ag.hma.rocks` | ✅ | ✅ |
| Argentina |  | Buenos Aires | `ar.hma.rocks` | ✅ | ✅ |
| Armenia |  | Tsaghkadzor | `am.hma.rocks` | ✅ | ✅ |
| Aruba |  | Palm Beach | `aw.hma.rocks` | ✅ | ✅ |
| Australia | New South Wales | Sydney | `au.hma.rocks` | ✅ | ✅ |
| Austria | Carinthia | Klagenfurt | `at.hma.rocks` | ✅ | ✅ |
| Azerbaijan |  | Qusar | `az.hma.rocks` | ✅ | ✅ |
| Bahamas |  | Freeport | `bs.hma.rocks` | ✅ | ✅ |
| Bahrain |  | Manama | `bh.hma.rocks` | ✅ | ✅ |
| Bangladesh |  | Dhaka | `bd.hma.rocks` | ✅ | ✅ |
| Barbados |  | Worthing | `bb.hma.rocks` | ✅ | ✅ |
| Belarus |  | Minsk | `by.hma.rocks` | ✅ | ✅ |
| Belgium |  | Brussels | `be.hma.rocks` | ✅ | ✅ |
| Belize |  | Belize City | `bz.hma.rocks` | ✅ | ✅ |
| Benin |  | Cotonou | `bj.hma.rocks` | ✅ | ✅ |
| Bermuda |  | Hamilton | `bm.hma.rocks` | ✅ | ✅ |
| Bhutan |  | Thimphu | `bt.hma.rocks` | ✅ | ✅ |
| Bolivia |  | Santa Cruz | `bo.hma.rocks` | ✅ | ✅ |
| Bosnia |  | Sarajevo | `ba.hma.rocks` | ✅ | ✅ |
| Botswana |  | Gaborone | `bw.hma.rocks` | ✅ | ✅ |
| Brazil |  | Joao Pessoa | `br.hma.rocks` | ✅ | ✅ |
| British Virgin Islands |  | Tortola | `vg.hma.rocks` | ✅ | ✅ |
| Brunei |  | Jerudong | `bn.hma.rocks` | ✅ | ✅ |
| Bulgaria |  | Sofia | `bg.hma.rocks` | ✅ | ✅ |
| Burkina Faso |  | Ouagadougou | `bf.hma.rocks` | ✅ | ✅ |
| Burundi |  | Bujumbura | `bi.hma.rocks` | ✅ | ✅ |
| Cambodia |  | Phnom Penh | `kh.hma.rocks` | ✅ | ✅ |
| Cameroon |  | Yaounde | `cm.hma.rocks` | ✅ | ✅ |
| Canada | British Columbia | Vancouver | `ca.hma.rocks` | ✅ | ✅ |
| Cape Verde |  | Cidade Velha | `cv.hma.rocks` | ✅ | ✅ |
| Cayman Islands |  | Spot Bay | `ky.hma.rocks` | ✅ | ✅ |
| Central African Republic |  | Bangassou | `cf.hma.rocks` | ✅ | ✅ |
| Chad |  | N'Djamena | `td.hma.rocks` | ✅ | ✅ |
| Chile |  | Santiago | `cl.hma.rocks` | ✅ | ✅ |
| China | Sichuan Sheng | Chengdu | `cn.hma.rocks` | ✅ | ✅ |
| Christmas Island |  | Flying Fish Cove | `cx.hma.rocks` | ✅ | ✅ |
| Cocos Islands |  | West Island | `cc.hma.rocks` | ✅ | ✅ |
| Colombia |  | San Andres | `co.hma.rocks` | ✅ | ✅ |
| Comoros |  | Ouani | `km.hma.rocks` | ✅ | ✅ |
| Congo |  | Kinshasa | `cd.hma.rocks` | ✅ | ✅ |
| Cook Islands |  | Avarua | `ck.hma.rocks` | ✅ | ✅ |
| Costa Rica |  | San Jose | `cr.hma.rocks` | ✅ | ✅ |
| Cote d'Ivoire |  | Yamoussoukro | `ci.hma.rocks` | ✅ | ✅ |
| Croatia |  | Zagreb | `hr.hma.rocks` | ✅ | ✅ |
| Cuba |  | Havana | `cu.hma.rocks` | ✅ | ✅ |
| Cyprus |  | Limassol | `cy.hma.rocks` | ✅ | ✅ |
| Czech Republic |  | Prague | `cz.hma.rocks` | ✅ | ✅ |
| Denmark |  | Copenhagen | `dk.hma.rocks` | ✅ | ✅ |
| Dominica |  | Marigot | `dm.hma.rocks` | ✅ | ✅ |
| Dominican Republic |  | Punta Cana | `do.hma.rocks` | ✅ | ✅ |
| Ecuador |  | Quito | `ec.hma.rocks` | ✅ | ✅ |
| Egypt |  | Cairo | `eg.hma.rocks` | ✅ | ✅ |
| El Salvador |  | San Miguel | `sv.hma.rocks` | ✅ | ✅ |
| Equatorial Guinea |  | Malabo | `gq.hma.rocks` | ✅ | ✅ |
| Eritrea |  | Asmara | `er.hma.rocks` | ✅ | ✅ |
| Estonia |  | Tallinn | `ee.hma.rocks` | ✅ | ✅ |
| Ethiopia |  | Gondar | `et.hma.rocks` | ✅ | ✅ |
| Falkland Islands |  | Stanley | `fk.hma.rocks` | ✅ | ✅ |
| Faroe Islands |  | Torshavn | `fo.hma.rocks` | ✅ | ✅ |
| Fiji |  | Nadi | `fj.hma.rocks` | ✅ | ✅ |
| Finland |  | Helsinki | `fi.hma.rocks` | ✅ | ✅ |
| France |  | Paris | `fr.hma.rocks` | ✅ | ✅ |
| Gabon |  | Libreville | `ga.hma.rocks` | ✅ | ✅ |
| Gambia |  | Serekunda | `gm.hma.rocks` | ✅ | ✅ |
| Georgia |  | Tbilisi | `ge.hma.rocks` | ✅ | ✅ |
| Germany | Hesse | Frankfurt | `de.hma.rocks` | ✅ | ✅ |
| Ghana |  | Accra | `gh.hma.rocks` | ✅ | ✅ |
| Gibraltar |  | Catalan | `gi.hma.rocks` | ✅ | ✅ |
| Greece |  | Patras | `gr.hma.rocks` | ✅ | ✅ |
| Greenland |  | Ilulissat | `gl.hma.rocks` | ✅ | ✅ |
| Grenada |  | Saint George | `gd.hma.rocks` | ✅ | ✅ |
| Guadeloupe |  | Le Gosier | `gp.hma.rocks` | ✅ | ✅ |
| Guam |  | Tamuning | `gu.hma.rocks` | ✅ | ✅ |
| Guatemala |  | Guatemala City | `gt.hma.rocks` | ✅ | ✅ |
| Guinea |  | Conakry | `gn.hma.rocks` | ✅ | ✅ |
| Guinea-Bissau |  | Bissau | `gw.hma.rocks` | ✅ | ✅ |
| Guyana |  | Barima-Waini | `gy.hma.rocks` | ✅ | ✅ |
| Haiti |  | Cap-Haitien | `ht.hma.rocks` | ✅ | ✅ |
| Honduras |  | Tegucigalpa | `hn.hma.rocks` | ✅ | ✅ |
| Hungary |  | Budapest | `hu.hma.rocks` | ✅ | ✅ |
| Iceland |  | Reykjavik | `is.hma.rocks` | ✅ | ✅ |
| India | Maharashtra | Mumbai | `in.hma.rocks` | ✅ | ✅ |
| Indonesia |  | Jakarta | `id.hma.rocks` | ✅ | ✅ |
| Iran |  | Isfahan | `ir.hma.rocks` | ✅ | ✅ |
| Iraq |  | Baghdad | `iq.hma.rocks` | ✅ | ✅ |
| Ireland |  | Dublin | `ie.hma.rocks` | ✅ | ✅ |
| Israel |  | Petah Tikva | `il.hma.rocks` | ✅ | ✅ |
| Italy | Pordenone | Porcia | `it.hma.rocks` | ✅ | ✅ |
| Jamaica |  | Montego Bay | `jm.hma.rocks` | ✅ | ✅ |
| Japan |  | Tokyo | `jp.hma.rocks` | ✅ | ✅ |
| Jordan |  | Amman | `jo.hma.rocks` | ✅ | ✅ |
| Kazakhstan |  | Shymkent | `kz.hma.rocks` | ✅ | ✅ |
| Kenya |  | Nairobi | `ke.hma.rocks` | ✅ | ✅ |
| Kiribati |  | Umwa Village | `ki.hma.rocks` | ✅ | ✅ |
| Kuwait |  | Kuwait City | `kw.hma.rocks` | ✅ | ✅ |
| Kyrgyzstan |  | Bishkek | `kg.hma.rocks` | ✅ | ✅ |
| Laos |  | Thakhek | `la.hma.rocks` | ✅ | ✅ |
| Latvia |  | Riga | `lv.hma.rocks` | ✅ | ✅ |
| Lebanon |  | Beirut | `lb.hma.rocks` | ✅ | ✅ |
| Lesotho |  | Peka | `ls.hma.rocks` | ✅ | ✅ |
| Liberia |  | Monrovia | `lr.hma.rocks` | ✅ | ✅ |
| Libya |  | Ghadames | `ly.hma.rocks` | ✅ | ✅ |
| Liechtenstein |  | Vaduz | `li.hma.rocks` | ✅ | ✅ |
| Lithuania |  | Siauliai | `lt.hma.rocks` | ✅ | ✅ |
| Luxembourg |  |  | `lu.hma.rocks` | ✅ | ✅ |
| Macau |  | Macau | `mo.hma.rocks` | ✅ | ✅ |
| Macedonia |  | Skopje | `mk.hma.rocks` | ✅ | ✅ |
| Madagascar |  | Antsiranana | `mg.hma.rocks` | ✅ | ✅ |
| Malawi |  | Lilongwe | `mw.hma.rocks` | ✅ | ✅ |
| Malaysia |  | Kuala Lumpur | `my.hma.rocks` | ✅ | ✅ |
| Maldives |  | Male | `mv.hma.rocks` | ✅ | ✅ |
| Mali |  | Bamako | `ml.hma.rocks` | ✅ | ✅ |
| Malta |  | Cospicua | `mt.hma.rocks` | ✅ | ✅ |
| Mauritius |  | Port Louis | `mu.hma.rocks` | ✅ | ✅ |
| Mexico | Sinaloa | Mazatlan | `mx.hma.rocks` | ✅ | ✅ |
| Moldova |  | Chisinau | `md.hma.rocks` | ✅ | ✅ |
| Monaco |  | Monaco | `mc.hma.rocks` | ✅ | ✅ |
| Mongolia |  | Suhbaatar | `mn.hma.rocks` | ✅ | ✅ |
| Montenegro |  | Becici | `me.hma.rocks` | ✅ | ✅ |
| Montserrat |  | Plymouth | `ms.hma.rocks` | ✅ | ✅ |
| Morocco |  | Fes | `ma.hma.rocks` | ✅ | ✅ |
| Mozambique |  | Pemba | `mz.hma.rocks` | ✅ | ✅ |
| Myanmar |  | Yangon | `mm.hma.rocks` | ✅ | ✅ |
| Namibia |  | Windhoek | `na.hma.rocks` | ✅ | ✅ |
| Nauru |  | Anabar | `nr.hma.rocks` | ✅ | ✅ |
| Nepal |  | Janakpur | `np.hma.rocks` | ✅ | ✅ |
| Netherlands |  | Amsterdam | `nl.hma.rocks` | ✅ | ✅ |
| New Caledonia |  | Noumea | `nc.hma.rocks` | ✅ | ✅ |
| New Zealand |  | Auckland | `nz.hma.rocks` | ✅ | ✅ |
| Nicaragua |  | Managua | `ni.hma.rocks` | ✅ | ✅ |
| Niger |  | Niamey | `ne.hma.rocks` | ✅ | ✅ |
| Nigeria |  | Lagos | `ng.hma.rocks` | ✅ | ✅ |
| Niue |  | Alofi | `nu.hma.rocks` | ✅ | ✅ |
| Norfolk Island |  | Kingston | `nf.hma.rocks` | ✅ | ✅ |
| North Korea |  | Manpo | `kp.hma.rocks` | ✅ | ✅ |
| Norway |  | Oslo | `no.hma.rocks` | ✅ | ✅ |
| Oman |  | Salalah | `om.hma.rocks` | ✅ | ✅ |
| Pakistan |  | Karachi | `pk.hma.rocks` | ✅ | ✅ |
| Palau |  | Melekeok | `pw.hma.rocks` | ✅ | ✅ |
| Palestine |  | Bethlehem | `ps.hma.rocks` | ✅ | ✅ |
| Panama |  | Panama City | `pa.hma.rocks` | ✅ | ✅ |
| Papua New Guinea |  | Alotau | `pg.hma.rocks` | ✅ | ✅ |
| Paraguay |  | Boqueron | `py.hma.rocks` | ✅ | ✅ |
| Peru |  | Cusco | `pe.hma.rocks` | ✅ | ✅ |
| Philippines |  | Baguio | `ph.hma.rocks` | ✅ | ✅ |
| Pitcairn Islands |  | Adamstown | `pn.hma.rocks` | ✅ | ✅ |
| Poland |  | Warsaw | `pl.hma.rocks` | ✅ | ✅ |
| Portugal |  | Leiria | `pt.hma.rocks` | ✅ | ✅ |
| Puerto Rico |  | San Juan | `pr.hma.rocks` | ✅ | ✅ |
| Qatar |  | Doha | `qa.hma.rocks` | ✅ | ✅ |
| Republicof Djibouti |  | Djibouti | `dj.hma.rocks` | ✅ | ✅ |
| Republicof Singapore |  | Singapore | `sg.hma.rocks` | ✅ | ✅ |
| Republicofthe Congo |  | Brazzaville | `cg.hma.rocks` | ✅ | ✅ |
| Romania |  | Bucharest | `ro.hma.rocks` | ✅ | ✅ |
| Russia |  | Moscow | `ru.hma.rocks` | ✅ | ✅ |
| Rwanda |  | Kigali | `rw.hma.rocks` | ✅ | ✅ |
| Saint Helena |  | Tristan Da Cunha | `sh.hma.rocks` | ✅ | ✅ |
| Saint Kittsand Nevis |  | Basseterre | `kn.hma.rocks` | ✅ | ✅ |
| Saint Lucia |  | Gros Islet | `lc.hma.rocks` | ✅ | ✅ |
| Saint Pierreand Miquelon |  | Saint-Pierre | `pm.hma.rocks` | ✅ | ✅ |
| Saint Vincentandthe Grenadines |  | Kingstown | `vc.hma.rocks` | ✅ | ✅ |
| Samoa |  | Matatufu | `ws.hma.rocks` | ✅ | ✅ |
| San Marino |  | San Marino | `sm.hma.rocks` | ✅ | ✅ |
| Sao Tomeand Principe |  | Sao Tome | `st.hma.rocks` | ✅ | ✅ |
| Saudi Arabia |  | Riyadh | `sa.hma.rocks` | ✅ | ✅ |
| Senegal |  | Dakar | `sn.hma.rocks` | ✅ | ✅ |
| Serbia |  | Belgrade | `rs.hma.rocks` | ✅ | ✅ |
| Slovakia |  | Bratislava | `sk.hma.rocks` | ✅ | ✅ |
| Slovenia |  | Vrhnika | `si.hma.rocks` | ✅ | ✅ |
| Solomon Islands |  | Honiara | `sb.hma.rocks` | ✅ | ✅ |
| Somalia |  | Afgooye | `so.hma.rocks` | ✅ | ✅ |
| South Africa |  | Johannesburg | `za.hma.rocks` | ✅ | ✅ |
| South Korea |  | Seoul | `kr.hma.rocks` | ✅ | ✅ |
| Spain |  | Alicante | `es.hma.rocks` | ✅ | ✅ |
| Sri Lanka |  | Moratuwa | `lk.hma.rocks` | ✅ | ✅ |
| Sudan |  | Khartoum | `sd.hma.rocks` | ✅ | ✅ |
| Suriname |  | Paramaribo | `sr.hma.rocks` | ✅ | ✅ |
| Svalbardand Jan Mayen |  | Longyearbyen | `sj.hma.rocks` | ✅ | ✅ |
| Swaziland |  | Manzini | `sz.hma.rocks` | ✅ | ✅ |
| Sweden | Stockholm | Nacka | `se.hma.rocks` | ✅ | ✅ |
| Switzerland |  | Zurich | `ch.hma.rocks` | ✅ | ✅ |
| Syria |  | Ad Darah | `sy.hma.rocks` | ✅ | ✅ |
| Taiwan |  | Taipei | `tw.hma.rocks` | ✅ | ✅ |
| Tajikistan |  | Dushanbe | `tj.hma.rocks` | ✅ | ✅ |
| Tanzania |  | Arusha | `tz.hma.rocks` | ✅ | ✅ |
| Thailand |  | Bangkok | `th.hma.rocks` | ✅ | ✅ |
| Togo |  | Lome | `tg.hma.rocks` | ✅ | ✅ |
| Tokelau |  | Atafu | `tk.hma.rocks` | ✅ | ✅ |
| Tonga |  | Nukualofa | `to.hma.rocks` | ✅ | ✅ |
| Trinidadand Tobago |  | San Fernando | `tt.hma.rocks` | ✅ | ✅ |
| Tunisia |  | Mahdia | `tn.hma.rocks` | ✅ | ✅ |
| Turkey |  | Istanbul | `tr.hma.rocks` | ✅ | ✅ |
| Turkmenistan |  | Ashgabat | `tm.hma.rocks` | ✅ | ✅ |
| Turksand Caicos Islands |  | Balfour Town | `tc.hma.rocks` | ✅ | ✅ |
| Tuvalu |  | Vaitupu | `tv.hma.rocks` | ✅ | ✅ |
| UK |  |  | `gb.hma.rocks` | ✅ | ✅ |
| UK |  | London | `london.gb.hma.rocks` | ✅ | ✅ |
| UK | Scotland | Glasgow | `scotland.gb.hma.rocks` | ✅ | ✅ |
| USA |  |  | `us.hma.rocks` | ✅ | ✅ |
| USA | Alabama | Montgomery | `al.us.hma.rocks` | ✅ | ✅ |
| USA | Alaska | Anchorage | `ak.us.hma.rocks` | ✅ | ✅ |
| USA | Arizona | Phoenix | `az.us.hma.rocks` | ✅ | ✅ |
| USA | Arkansas | Magnolia | `ar.us.hma.rocks` | ✅ | ✅ |
| USA | California | Los Angeles | `ca.us.hma.rocks` | ✅ | ✅ |
| USA | Connecticut | Trumbull | `ct.us.hma.rocks` | ✅ | ✅ |
| USA | Delaware | Wilmington | `de.us.hma.rocks` | ✅ | ✅ |
| USA | Florida | Miami | `fl.us.hma.rocks` | ✅ | ✅ |
| USA | Georgia | Atlanta | `ga.us.hma.rocks` | ✅ | ✅ |
| USA | Hawaii | Honolulu | `hi.us.hma.rocks` | ✅ | ✅ |
| USA | Idaho | Idaho Falls | `id.us.hma.rocks` | ✅ | ✅ |
| USA | Illinois | Chicago | `il.us.hma.rocks` | ✅ | ✅ |
| USA | Indiana | South Bend | `in.us.hma.rocks` | ✅ | ✅ |
| USA | Iowa | Des Moines | `ia.us.hma.rocks` | ✅ | ✅ |
| USA | Kansas | Wichita | `ks.us.hma.rocks` | ✅ | ✅ |
| USA | Kentucky | Louisville | `ky.us.hma.rocks` | ✅ | ✅ |
| USA | Louisiana | New Orleans | `la.us.hma.rocks` | ✅ | ✅ |
| USA | Maine | Bath | `me.us.hma.rocks` | ✅ | ✅ |
| USA | Maryland | Baltimore | `md.us.hma.rocks` | ✅ | ✅ |
| USA | Massachusetts | Boston | `ma.us.hma.rocks` | ✅ | ✅ |
| USA | Michigan | Lansing | `mi.us.hma.rocks` | ✅ | ✅ |
| USA | Minnesota | Saint Paul | `mn.us.hma.rocks` | ✅ | ✅ |
| USA | Mississippi | Louisville | `ms.us.hma.rocks` | ✅ | ✅ |
| USA | Missouri | Kansas City | `mo.us.hma.rocks` | ✅ | ✅ |
| USA | Montana | Billings | `mt.us.hma.rocks` | ✅ | ✅ |
| USA | Nebraska | Omaha | `ne.us.hma.rocks` | ✅ | ✅ |
| USA | Nevada | Las Vegas | `nv.us.hma.rocks` | ✅ | ✅ |
| USA | New Hampshire | Bedford | `nh.us.hma.rocks` | ✅ | ✅ |
| USA | New York | Manhattan | `ny.us.hma.rocks` | ✅ | ✅ |
| USA | North Carolina | Asheville | `nc.us.hma.rocks` | ✅ | ✅ |
| USA | North Dakota | Grand Forks | `nd.us.hma.rocks` | ✅ | ✅ |
| USA | Ohio | Columbus | `oh.us.hma.rocks` | ✅ | ✅ |
| USA | Oklahoma | Oklahoma City | `ok.us.hma.rocks` | ✅ | ✅ |
| USA | Pennsylvania | Wilkes-Barre | `pa.us.hma.rocks` | ✅ | ✅ |
| USA | Rhode Island | Providence | `ri.us.hma.rocks` | ✅ | ✅ |
| USA | South Carolina | Columbia | `sc.us.hma.rocks` | ✅ | ✅ |
| USA | South Dakota | Sioux Falls | `sd.us.hma.rocks` | ✅ | ✅ |
| USA | Tennessee | Nashville | `tn.us.hma.rocks` | ✅ | ✅ |
| USA | Texas | Dallas | `tx.us.hma.rocks` | ✅ | ✅ |
| USA | Utah | Salt Lake City | `ut.us.hma.rocks` | ✅ | ✅ |
| USA | Vermont | Rutland | `vt.us.hma.rocks` | ✅ | ✅ |
| USA | Virginia | Ashburn | `va.us.hma.rocks` | ✅ | ✅ |
| USA | Washington | Seattle | `wa.us.hma.rocks` | ✅ | ✅ |
| USA | West Virginia | Philippi | `wv.us.hma.rocks` | ✅ | ✅ |
| USA | Wisconsin | Madison | `wi.us.hma.rocks` | ✅ | ✅ |
| USA | Wyoming | Cheyenne | `wy.us.hma.rocks` | ✅ | ✅ |
| Uganda |  | Kampala | `ug.hma.rocks` | ✅ | ✅ |
| Ukraine |  | Odessa | `ua.hma.rocks` | ✅ | ✅ |
| United Arab Emirates |  | Dubai | `ae.hma.rocks` | ✅ | ✅ |
| Uruguay |  | Montevideo | `uy.hma.rocks` | ✅ | ✅ |
| Uzbekistan |  | Samarkand | `uz.hma.rocks` | ✅ | ✅ |
| Vanuatu |  | Loltong | `vu.hma.rocks` | ✅ | ✅ |
| Vatican |  | Vatican City | `va.hma.rocks` | ✅ | ✅ |
| Venezuela |  | Caracas | `ve.hma.rocks` | ✅ | ✅ |
| Vietnam |  | Ho Chi Minh City | `vn.hma.rocks` | ✅ | ✅ |
| Yemen |  | Sanaa | `ye.hma.rocks` | ✅ | ✅ |
| Zambia |  | Lusaka | `zm.hma.rocks` | ✅ | ✅ |
| Zimbabwe |  | Harare | `zw.hma.rocks` | ✅ | ✅ |
