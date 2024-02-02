The following table was made using the code in [archeology](https://github.com/glenn-horton-smith/searchingfornues/tree/archeology/archeology) as follows:

<pre>
$ sqlite3 < archeology/create_tables.sql
$ time python3.8 archeology/make_table.py fill_db_tables archeology/TTree-making-files.txt

real	0m7.095s
user	0m0.979s
sys	0m0.440s

$ python3.8 archeology/make_table.py write_html_table treeinfo.db
</pre>

Below is the resulting table. (Note the links will bring up the current version of whatever is in https://github.com/ubneutrinos/searchingfornues/blob/v30genie/. Since v30genie is a branch and not a tag, if you want to see what was actually in that branch as of 2024-02-02 you should check the commit date on the file.)

<table style="width: 100%; height:100%">
<tr><th>Leaf Def.</th>
<th>Tree Name</th>
<th>Branch Creation File Line</th>
<th>Source File Comments</th>
<th>Source File Assignments</th></tr>
<tr><td>Ashr_q/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L175">:175</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L193">:193</a> _Ashr_x = _Ashr_y = _Ashr_z = _Ashr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L351">:351</a> _Ashr_q = QMax;</td></tr>
<tr><td>Ashr_x/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L172">:172</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L193">:193</a> _Ashr_x = _Ashr_y = _Ashr_z = _Ashr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L353">:353</a> _Ashr_x = shr-&gt;ShowerStart().X();</td></tr>
<tr><td>Ashr_y/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L173">:173</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L193">:193</a> _Ashr_x = _Ashr_y = _Ashr_z = _Ashr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L354">:354</a> _Ashr_y = shr-&gt;ShowerStart().Y();</td></tr>
<tr><td>Ashr_z/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L174">:174</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L193">:193</a> _Ashr_x = _Ashr_y = _Ashr_z = _Ashr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L355">:355</a> _Ashr_z = shr-&gt;ShowerStart().Z();</td></tr>
<tr><td>CosmicDirAll2DEnds/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L389">:389</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L95">:95</a> float _CosmicDirAll2DEnds;// cosine of 2D direction difference between shower cluster and closest cluster from pfps not in the neutrino slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L148">:148</a> _CosmicDirAll2DEnds = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L360">:360</a> _CosmicDirAll2DEnds = dirmin2dends;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L400">:400</a> _CosmicDirAll2DEnds = 9999.;</td></tr>
<tr><td>CosmicDirAll2DOvlp/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L391">:391</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L97">:97</a> float _CosmicDirAll2DOvlp;// cosine of 2D direction difference between shower cluster and cluster whose endpoints for the closest line</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L150">:150</a> _CosmicDirAll2DOvlp = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L364">:364</a> _CosmicDirAll2DOvlp = dirmin2dovlp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L402">:402</a> _CosmicDirAll2DOvlp = 9999.;</td></tr>
<tr><td>CosmicDirAll3D/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L387">:387</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L93">:93</a> float _CosmicDirAll3D;    // cosine of 3D direction difference between shower and closest pfp not in the neutrino slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L146">:146</a> _CosmicDirAll3D = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L280">:280</a> _CosmicDirAll3D = tkv[0]-&gt;StartDirection&lt;TVector3&gt;().Dot(shrDir);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L398">:398</a> _CosmicDirAll3D = 9999.;</td></tr>
<tr><td>CosmicIP/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L385">:385</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L91">:91</a> float _CosmicIP;          // 3D distance of shower start from closest spacepoint of primary muon (i.e. cosmic)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L144">:144</a> _CosmicIP = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L269">:269</a> if (dmin &lt; _CosmicIP) _CosmicIP = dmin;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L396">:396</a> _CosmicIP = 9999.;</td></tr>
<tr><td>CosmicIPAll2DEnds/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L388">:388</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L94">:94</a> float _CosmicIPAll2DEnds; // 2D distance of shower cluster endpoints from closest cluster endpoints from any pfp not in the neutrino slice (minimum fron all planes)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L147">:147</a> _CosmicIPAll2DEnds = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L359">:359</a> _CosmicIPAll2DEnds = dmin2dends;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L399">:399</a> _CosmicIPAll2DEnds = 9999.;</td></tr>
<tr><td>CosmicIPAll2DOvlp/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L390">:390</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L96">:96</a> float _CosmicIPAll2DOvlp; // 2D distance of shower cluster endpoints from closest line connecting cluster endpoints from any pfp not in the neutrino slice (minimum fron all planes)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L149">:149</a> _CosmicIPAll2DOvlp = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L363">:363</a> _CosmicIPAll2DOvlp = dmin2dovlp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L401">:401</a> _CosmicIPAll2DOvlp = 9999.;</td></tr>
<tr><td>CosmicIPAll3D/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CosmicIP_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L386">:386</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L92">:92</a> float _CosmicIPAll3D;     // 3D distance of shower start from closest spacepoint of any pfp not in the neutrino slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L145">:145</a> _CosmicIPAll3D = 9999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L277">:277</a> _CosmicIPAll3D = dmin;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CosmicIP_tool.cc#L397">:397</a> _CosmicIPAll3D = 9999.;</td></tr>
<tr><td>CylFrac1h_1cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L807">:807</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L546">:546</a> _CylFrac1h_1cm = DoCylFracCalc(PFPcloud1h, shrFirst, PFPcentroid, 1.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L857">:857</a> _CylFrac_1cm = -1; _CylFrac1h_1cm = -1; _CylFrac2h_1cm = -1;</td></tr>
<tr><td>CylFrac1h_2cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L811">:811</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L550">:550</a> _CylFrac1h_2cm = DoCylFracCalc(PFPcloud1h, shrFirst, PFPcentroid, 2.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L858">:858</a> _CylFrac_2cm = -1; _CylFrac1h_2cm = -1; _CylFrac2h_2cm = -1;</td></tr>
<tr><td>CylFrac1h_3cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L815">:815</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L554">:554</a> _CylFrac1h_3cm = DoCylFracCalc(PFPcloud1h, shrFirst, PFPcentroid, 3.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L859">:859</a> _CylFrac_3cm = -1; _CylFrac1h_3cm = -1; _CylFrac2h_3cm = -1;</td></tr>
<tr><td>CylFrac1h_4cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L819">:819</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L558">:558</a> _CylFrac1h_4cm = DoCylFracCalc(PFPcloud1h, shrFirst, PFPcentroid, 4.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L860">:860</a> _CylFrac_4cm = -1; _CylFrac1h_4cm = -1; _CylFrac2h_4cm = -1;</td></tr>
<tr><td>CylFrac1h_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L823">:823</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L562">:562</a> _CylFrac1h_5cm = DoCylFracCalc(PFPcloud1h, shrFirst, PFPcentroid, 5.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L861">:861</a> _CylFrac_5cm = -1; _CylFrac1h_5cm = -1; _CylFrac2h_5cm = -1;</td></tr>
<tr><td>CylFrac2h_1cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L808">:808</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L547">:547</a> _CylFrac2h_1cm = DoCylFracCalc(PFPcloud2h, shrFirst, PFPcentroid, 1.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L857">:857</a> _CylFrac_1cm = -1; _CylFrac1h_1cm = -1; _CylFrac2h_1cm = -1;</td></tr>
<tr><td>CylFrac2h_2cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L812">:812</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L551">:551</a> _CylFrac2h_2cm = DoCylFracCalc(PFPcloud2h, shrFirst, PFPcentroid, 2.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L858">:858</a> _CylFrac_2cm = -1; _CylFrac1h_2cm = -1; _CylFrac2h_2cm = -1;</td></tr>
<tr><td>CylFrac2h_3cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L816">:816</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L555">:555</a> _CylFrac2h_3cm = DoCylFracCalc(PFPcloud2h, shrFirst, PFPcentroid, 3.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L859">:859</a> _CylFrac_3cm = -1; _CylFrac1h_3cm = -1; _CylFrac2h_3cm = -1;</td></tr>
<tr><td>CylFrac2h_4cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L820">:820</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L559">:559</a> _CylFrac2h_4cm = DoCylFracCalc(PFPcloud2h, shrFirst, PFPcentroid, 4.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L860">:860</a> _CylFrac_4cm = -1; _CylFrac1h_4cm = -1; _CylFrac2h_4cm = -1;</td></tr>
<tr><td>CylFrac2h_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L824">:824</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L563">:563</a> _CylFrac2h_5cm = DoCylFracCalc(PFPcloud2h, shrFirst, PFPcentroid, 5.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L861">:861</a> _CylFrac_5cm = -1; _CylFrac1h_5cm = -1; _CylFrac2h_5cm = -1;</td></tr>
<tr><td>CylFrac_1cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L806">:806</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L545">:545</a> _CylFrac_1cm = DoCylFracCalc(PFPcloud, shrFirst, PFPcentroid, 1.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L857">:857</a> _CylFrac_1cm = -1; _CylFrac1h_1cm = -1; _CylFrac2h_1cm = -1;</td></tr>
<tr><td>CylFrac_2cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L810">:810</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L549">:549</a> _CylFrac_2cm = DoCylFracCalc(PFPcloud, shrFirst, PFPcentroid, 2.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L858">:858</a> _CylFrac_2cm = -1; _CylFrac1h_2cm = -1; _CylFrac2h_2cm = -1;</td></tr>
<tr><td>CylFrac_3cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L814">:814</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L553">:553</a> _CylFrac_3cm = DoCylFracCalc(PFPcloud, shrFirst, PFPcentroid, 3.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L859">:859</a> _CylFrac_3cm = -1; _CylFrac1h_3cm = -1; _CylFrac2h_3cm = -1;</td></tr>
<tr><td>CylFrac_4cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L818">:818</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L557">:557</a> _CylFrac_4cm = DoCylFracCalc(PFPcloud, shrFirst, PFPcentroid, 4.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L860">:860</a> _CylFrac_4cm = -1; _CylFrac1h_4cm = -1; _CylFrac2h_4cm = -1;</td></tr>
<tr><td>CylFrac_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L822">:822</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L561">:561</a> _CylFrac_5cm = DoCylFracCalc(PFPcloud, shrFirst, PFPcentroid, 5.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L861">:861</a> _CylFrac_5cm = -1; _CylFrac1h_5cm = -1; _CylFrac2h_5cm = -1;</td></tr>
<tr><td>DeltaMed/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L798">:798</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L537">:537</a> _DeltaMed = DoDeltaMed(PFPcloud, shrFirst, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L854">:854</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaMed1h = -1; _DeltaMed2h = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L855">:855</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaRMS1h = -1; _DeltaRMS2h = -1;</td></tr>
<tr><td>DeltaMed1h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L799">:799</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L538">:538</a> _DeltaMed1h = DoDeltaMed(PFPcloud1h, shrFirst, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L854">:854</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaMed1h = -1; _DeltaMed2h = -1;</td></tr>
<tr><td>DeltaMed2h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L800">:800</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L539">:539</a> _DeltaMed2h = DoDeltaMed(PFPcloud2h, shrFirst, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L854">:854</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaMed1h = -1; _DeltaMed2h = -1;</td></tr>
<tr><td>DeltaRMS/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L802">:802</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L541">:541</a> _DeltaRMS = DoDeltaRMS(PFPcloud, shrFirst, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L854">:854</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaMed1h = -1; _DeltaMed2h = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L855">:855</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaRMS1h = -1; _DeltaRMS2h = -1;</td></tr>
<tr><td>DeltaRMS1h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L803">:803</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L542">:542</a> _DeltaRMS1h = DoDeltaRMS(PFPcloud1h, shrFirst, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L855">:855</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaRMS1h = -1; _DeltaRMS2h = -1;</td></tr>
<tr><td>DeltaRMS2h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L804">:804</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L543">:543</a> _DeltaRMS2h = DoDeltaRMS(PFPcloud2h, shrFirst, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L855">:855</a> _DeltaMed = -1; _DeltaRMS = -1; _DeltaRMS1h = -1; _DeltaRMS2h = -1;</td></tr>
<tr><td>NeutrinoEnergy0/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoEnergy_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L231">:231</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L200">:200</a> _NeutrinoEnergy0 += dE;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L213">:213</a> _NeutrinoEnergy0 += pxy_shr_v[0]-&gt;Energy()[0] / fShrEnergyBias;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L243">:243</a> _NeutrinoEnergy0 = 0;</td></tr>
<tr><td>NeutrinoEnergy1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoEnergy_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L232">:232</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L202">:202</a> _NeutrinoEnergy1 += dE;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L214">:214</a> _NeutrinoEnergy1 += pxy_shr_v[0]-&gt;Energy()[1] / fShrEnergyBias;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L244">:244</a> _NeutrinoEnergy1 = 0;</td></tr>
<tr><td>NeutrinoEnergy2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoEnergy_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L233">:233</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L204">:204</a> _NeutrinoEnergy2 += dE;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L215">:215</a> _NeutrinoEnergy2 += pxy_shr_v[0]-&gt;Energy()[2] / fShrEnergyBias;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L245">:245</a> _NeutrinoEnergy2 = 0;</td></tr>
<tr><td>PCAWin_1Cr_2_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L784">:784</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L693">:693</a> _shrPCA1CMed_2_5cm = CalcMed(_PCAWin_1Cr_2_5cm); //</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L698">:698</a> if (_PCAWin_1Cr_2_5cm[i] &lt; 0.9 &amp;&amp; _PCAWin_1Cr_2_5cm[i] &gt;= 0 &amp;&amp; i == 0){<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L701">:701</a> }else if(_PCAWin_1Cr_2_5cm[i] &lt; 0.9 &amp;&amp; _PCAWin_1Cr_2_5cm[i] &gt;= 0){</td></tr>
<tr><td>PCAWin_1Cr_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L769">:769</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L613">:613</a> _shrPCA1CMed_5cm = CalcMed(_PCAWin_1Cr_5cm); //</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L618">:618</a> //cout &lt;&lt; &quot;IVAN: evt.sub.evt: &quot; &lt;&lt; e.run() &lt;&lt; &quot;.&quot; &lt;&lt; e.subRun() &lt;&lt; &quot;.&quot; &lt;&lt; e.event() &lt;&lt; &quot;_PCAWin_1Cr_5cm[&quot; &lt;&lt; i &lt;&lt; &quot;] = &quot; &lt;&lt; _PCAWin_1Cr_5cm[i] &lt;&lt; &quot;, _shrStart_5cm = &quot; &lt;&lt; _PCAWin_dist_5cm[i] &lt;&lt; endl;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L619">:619</a> if (_PCAWin_1Cr_5cm[i] &lt; 0.9 &amp;&amp; _PCAWin_1Cr_5cm[i] &gt;= 0 &amp;&amp; i == 0){<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L622">:622</a> }else if(_PCAWin_1Cr_5cm[i] &lt; 0.9 &amp;&amp; _PCAWin_1Cr_5cm[i] &gt;= 0){</td></tr>
<tr><td>PCAWin_2Cr_2_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L785">:785</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_2Cr_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L770">:770</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_3Cr_2_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L786">:786</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_3Cr_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L771">:771</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_dist_2_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L787">:787</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_dist_5cm ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L772">:772</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_npts_2_5cm ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L788">:788</a></td>
<td></td>
<td></td></tr>
<tr><td>PCAWin_npts_5cm ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L773">:773</a></td>
<td></td>
<td></td></tr>
<tr><td>Pshr_q/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L179">:179</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L194">:194</a> _Pshr_x = _Pshr_y = _Pshr_z = _Pshr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L502">:502</a> _Pshr_q = out_clus_v[2].Integral();</td></tr>
<tr><td>Pshr_x/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L176">:176</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L194">:194</a> _Pshr_x = _Pshr_y = _Pshr_z = _Pshr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L503">:503</a> _Pshr_x = xyz[0];</td></tr>
<tr><td>Pshr_y/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L177">:177</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L194">:194</a> _Pshr_x = _Pshr_y = _Pshr_z = _Pshr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L504">:504</a> _Pshr_y = xyz[1];</td></tr>
<tr><td>Pshr_z/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L178">:178</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L194">:194</a> _Pshr_x = _Pshr_y = _Pshr_z = _Pshr_q = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L505">:505</a> _Pshr_z = xyz[2];</td></tr>
<tr><td>RootinoFix/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L537">:537</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L308">:308</a> _RootinoFix = evtwgt_map.find(&quot;RootinoFix_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L585">:585</a> _RootinoFix = 1;</td></tr>
<tr><td>SliceCaloEnergy0/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoEnergy_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L235">:235</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L156">:156</a> _SliceCaloEnergy0 += clus_hit_v[h]-&gt;Integral() * fADCtoMeVMIP;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L247">:247</a> _SliceCaloEnergy0 = 0;</td></tr>
<tr><td>SliceCaloEnergy1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoEnergy_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L236">:236</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L160">:160</a> _SliceCaloEnergy1 += clus_hit_v[h]-&gt;Integral() * fADCtoMeVMIP;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L248">:248</a> _SliceCaloEnergy1 = 0;</td></tr>
<tr><td>SliceCaloEnergy2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoEnergy_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L237">:237</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L164">:164</a> _SliceCaloEnergy2 += clus_hit_v[h]-&gt;Integral() * fADCtoMeVMIP;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoEnergy_tool.cc#L249">:249</a> _SliceCaloEnergy2 = 0;</td></tr>
<tr><td>X_SpcPts_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L732">:732</a></td>
<td></td>
<td></td></tr>
<tr><td>Y_SpcPts_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L733">:733</a></td>
<td></td>
<td></td></tr>
<tr><td>Z_SpcPts_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L734">:734</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>_closestNuCosmicDist/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L358">:358</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L121">:121</a> Double_t _closestNuCosmicDist  =  999999999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L272">:272</a> _closestNuCosmicDist = currentDistNu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L419">:419</a> _closestNuCosmicDist  =  999999999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:334</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L116">:116</a> Double_t _closestNuCosmicDist  =  999999999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L261">:261</a> _closestNuCosmicDist = currentDistNu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L393">:393</a> _closestNuCosmicDist  =  999999999.;</td></tr>
<tr><td rowspan=2>_closestRandCosmicDist/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L376">:376</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L131">:131</a> Double_t _closestRandCosmicDist=  999999999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L291">:291</a> _closestRandCosmicDist = currentDistRand;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L436">:436</a> _closestRandCosmicDist =  999999999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:351</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L126">:126</a> Double_t _closestRandCosmicDist=  999999999.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L280">:280</a> _closestRandCosmicDist = currentDistRand;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L410">:410</a> _closestRandCosmicDist =  999999999.;</td></tr>
<tr><td>_is_nu_reco/B</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L663">:663</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L302">:302</a> _is_nu_reco = false; //flag that shows whether a neutrino has been reconstructed in this event</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L302">:302</a> _is_nu_reco = false; //flag that shows whether a neutrino has been reconstructed in this event<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L320">:320</a> _is_nu_reco = true;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L762">:762</a> _is_nu_reco = false;</td></tr>
<tr><td rowspan=2>_kMaxCosm/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L330">:330</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L15">:15</a> int _kMaxCosm=200;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:308</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L16">:16</a> int _kMaxCosm=200;</td></tr>
<tr><td rowspan=2>_nAssnCosmics/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L329">:329</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L217">:217</a> _nAssnCosmics = (int)t0tags.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L392">:392</a> _nAssnCosmics = -1;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:307</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L206">:206</a> _nAssnCosmics = (int)t0tags.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L366">:366</a> _nAssnCosmics = -1;</td></tr>
<tr><td rowspan=2>_nu_cosmic_End_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L353">:353</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L119">:119</a> Double_t _nu_cosmic_End_x  ,_nu_cosmic_End_y  ,_nu_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L281">:281</a> _nu_cosmic_End_x   = track.End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L415">:415</a> _nu_cosmic_End_x   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:330</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L114">:114</a> Double_t _nu_cosmic_End_x  ,_nu_cosmic_End_y  ,_nu_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L270">:270</a> _nu_cosmic_End_x   = track.End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L389">:389</a> _nu_cosmic_End_x   = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_End_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L354">:354</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L119">:119</a> Double_t _nu_cosmic_End_x  ,_nu_cosmic_End_y  ,_nu_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L282">:282</a> _nu_cosmic_End_y   = track.End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L416">:416</a> _nu_cosmic_End_y   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:331</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L114">:114</a> Double_t _nu_cosmic_End_x  ,_nu_cosmic_End_y  ,_nu_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L271">:271</a> _nu_cosmic_End_y   = track.End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L390">:390</a> _nu_cosmic_End_y   = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_End_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L355">:355</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L119">:119</a> Double_t _nu_cosmic_End_x  ,_nu_cosmic_End_y  ,_nu_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L283">:283</a> _nu_cosmic_End_z   = track.End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L417">:417</a> _nu_cosmic_End_z   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:332</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L114">:114</a> Double_t _nu_cosmic_End_x  ,_nu_cosmic_End_y  ,_nu_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L272">:272</a> _nu_cosmic_End_z   = track.End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L391">:391</a> _nu_cosmic_End_z   = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_Length/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L349">:349</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L117">:117</a> Double_t _nu_cosmic_Length;                           // length of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L277">:277</a> _nu_cosmic_Length  = track.Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L411">:411</a> _nu_cosmic_Length  = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:326</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L112">:112</a> Double_t _nu_cosmic_Length;                           // length of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L266">:266</a> _nu_cosmic_Length  = track.Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L385">:385</a> _nu_cosmic_Length  = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_Start_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L350">:350</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L118">:118</a> Double_t _nu_cosmic_Start_x,_nu_cosmic_Start_y,_nu_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L278">:278</a> _nu_cosmic_Start_x = track.Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L412">:412</a> _nu_cosmic_Start_x = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:327</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L113">:113</a> Double_t _nu_cosmic_Start_x,_nu_cosmic_Start_y,_nu_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L267">:267</a> _nu_cosmic_Start_x = track.Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L386">:386</a> _nu_cosmic_Start_x = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_Start_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L351">:351</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L118">:118</a> Double_t _nu_cosmic_Start_x,_nu_cosmic_Start_y,_nu_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L279">:279</a> _nu_cosmic_Start_y = track.Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L413">:413</a> _nu_cosmic_Start_y = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:328</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L113">:113</a> Double_t _nu_cosmic_Start_x,_nu_cosmic_Start_y,_nu_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L268">:268</a> _nu_cosmic_Start_y = track.Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L387">:387</a> _nu_cosmic_Start_y = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_Start_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L352">:352</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L118">:118</a> Double_t _nu_cosmic_Start_x,_nu_cosmic_Start_y,_nu_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L280">:280</a> _nu_cosmic_Start_z = track.Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L414">:414</a> _nu_cosmic_Start_z = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:329</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L113">:113</a> Double_t _nu_cosmic_Start_x,_nu_cosmic_Start_y,_nu_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L269">:269</a> _nu_cosmic_Start_z = track.Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L388">:388</a> _nu_cosmic_Start_z = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_TrackID/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L356">:356</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L284">:284</a> _nu_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L284">:284</a> _nu_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L418">:418</a> _nu_cosmic_TrackID = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:333</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L273">:273</a> _nu_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L273">:273</a> _nu_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L392">:392</a> _nu_cosmic_TrackID = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L346">:346</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L116">:116</a> Double_t _nu_cosmic_x, _nu_cosmic_y, _nu_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L274">:274</a> _nu_cosmic_x       = xyzNuCosm[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L408">:408</a> _nu_cosmic_x       = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:323</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L111">:111</a> Double_t _nu_cosmic_x, _nu_cosmic_y, _nu_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L263">:263</a> _nu_cosmic_x       = xyzNuCosm[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L382">:382</a> _nu_cosmic_x       = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L347">:347</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L116">:116</a> Double_t _nu_cosmic_x, _nu_cosmic_y, _nu_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L275">:275</a> _nu_cosmic_y       = xyzNuCosm[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L409">:409</a> _nu_cosmic_y       = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:324</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L111">:111</a> Double_t _nu_cosmic_x, _nu_cosmic_y, _nu_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L264">:264</a> _nu_cosmic_y       = xyzNuCosm[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L383">:383</a> _nu_cosmic_y       = -9999.;</td></tr>
<tr><td rowspan=2>_nu_cosmic_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L348">:348</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L116">:116</a> Double_t _nu_cosmic_x, _nu_cosmic_y, _nu_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L276">:276</a> _nu_cosmic_z       = xyzNuCosm[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L410">:410</a> _nu_cosmic_z       = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:325</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L111">:111</a> Double_t _nu_cosmic_x, _nu_cosmic_y, _nu_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L265">:265</a> _nu_cosmic_z       = xyzNuCosm[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L384">:384</a> _nu_cosmic_z       = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_End_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L372">:372</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L129">:129</a> Double_t _rand_cosmic_End_x  ,_rand_cosmic_End_y  ,_rand_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L300">:300</a> _rand_cosmic_End_x   = track.End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L432">:432</a> _rand_cosmic_End_x     = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:347</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L124">:124</a> Double_t _rand_cosmic_End_x  ,_rand_cosmic_End_y  ,_rand_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L289">:289</a> _rand_cosmic_End_x   = track.End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L406">:406</a> _rand_cosmic_End_x     = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_End_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L373">:373</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L129">:129</a> Double_t _rand_cosmic_End_x  ,_rand_cosmic_End_y  ,_rand_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L301">:301</a> _rand_cosmic_End_y   = track.End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L433">:433</a> _rand_cosmic_End_y     = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:348</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L124">:124</a> Double_t _rand_cosmic_End_x  ,_rand_cosmic_End_y  ,_rand_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L290">:290</a> _rand_cosmic_End_y   = track.End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L407">:407</a> _rand_cosmic_End_y     = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_End_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L374">:374</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L129">:129</a> Double_t _rand_cosmic_End_x  ,_rand_cosmic_End_y  ,_rand_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L302">:302</a> _rand_cosmic_End_z   = track.End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L434">:434</a> _rand_cosmic_End_z     = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:349</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L124">:124</a> Double_t _rand_cosmic_End_x  ,_rand_cosmic_End_y  ,_rand_cosmic_End_z  ; // End point of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L291">:291</a> _rand_cosmic_End_z   = track.End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L408">:408</a> _rand_cosmic_End_z     = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_Length/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L368">:368</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L127">:127</a> Double_t _rand_cosmic_Length;                           // length of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L296">:296</a> _rand_cosmic_Length  = track.Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L428">:428</a> _rand_cosmic_Length    = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:343</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L122">:122</a> Double_t _rand_cosmic_Length;                           // length of the cosmic track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L285">:285</a> _rand_cosmic_Length  = track.Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L402">:402</a> _rand_cosmic_Length    = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_Start_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L369">:369</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L128">:128</a> Double_t _rand_cosmic_Start_x,_rand_cosmic_Start_y,_rand_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L297">:297</a> _rand_cosmic_Start_x = track.Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L429">:429</a> _rand_cosmic_Start_x   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:344</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L123">:123</a> Double_t _rand_cosmic_Start_x,_rand_cosmic_Start_y,_rand_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L286">:286</a> _rand_cosmic_Start_x = track.Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L403">:403</a> _rand_cosmic_Start_x   = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_Start_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L370">:370</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L128">:128</a> Double_t _rand_cosmic_Start_x,_rand_cosmic_Start_y,_rand_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L298">:298</a> _rand_cosmic_Start_y = track.Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L430">:430</a> _rand_cosmic_Start_y   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:345</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L123">:123</a> Double_t _rand_cosmic_Start_x,_rand_cosmic_Start_y,_rand_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L287">:287</a> _rand_cosmic_Start_y = track.Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L404">:404</a> _rand_cosmic_Start_y   = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_Start_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L371">:371</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L128">:128</a> Double_t _rand_cosmic_Start_x,_rand_cosmic_Start_y,_rand_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L299">:299</a> _rand_cosmic_Start_z = track.Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L431">:431</a> _rand_cosmic_Start_z   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:346</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L123">:123</a> Double_t _rand_cosmic_Start_x,_rand_cosmic_Start_y,_rand_cosmic_Start_z; // Start point of the cosmics track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L288">:288</a> _rand_cosmic_Start_z = track.Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L405">:405</a> _rand_cosmic_Start_z   = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_TrackID/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L375">:375</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L303">:303</a> _rand_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L303">:303</a> _rand_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L435">:435</a> _rand_cosmic_TrackID   = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:350</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L292">:292</a> _rand_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L292">:292</a> _rand_cosmic_TrackID = 0.;// Needs to be something like track.key();  CHANGE CHANGE CHANGE<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L409">:409</a> _rand_cosmic_TrackID   = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L365">:365</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L126">:126</a> Double_t _rand_cosmic_x, _rand_cosmic_y, _rand_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L293">:293</a> _rand_cosmic_x       = xyzNuCosm[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L425">:425</a> _rand_cosmic_x         = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:340</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L121">:121</a> Double_t _rand_cosmic_x, _rand_cosmic_y, _rand_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L282">:282</a> _rand_cosmic_x       = xyzNuCosm[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L399">:399</a> _rand_cosmic_x         = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L366">:366</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L126">:126</a> Double_t _rand_cosmic_x, _rand_cosmic_y, _rand_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L294">:294</a> _rand_cosmic_y       = xyzNuCosm[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L426">:426</a> _rand_cosmic_y         = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:341</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L121">:121</a> Double_t _rand_cosmic_x, _rand_cosmic_y, _rand_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L283">:283</a> _rand_cosmic_y       = xyzNuCosm[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L400">:400</a> _rand_cosmic_y         = -9999.;</td></tr>
<tr><td rowspan=2>_rand_cosmic_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L367">:367</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L126">:126</a> Double_t _rand_cosmic_x, _rand_cosmic_y, _rand_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L295">:295</a> _rand_cosmic_z       = xyzNuCosm[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L427">:427</a> _rand_cosmic_z         = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:342</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L121">:121</a> Double_t _rand_cosmic_x, _rand_cosmic_y, _rand_cosmic_z;    // position of closest trjPoint of the cosmic to the neutrino</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L284">:284</a> _rand_cosmic_z       = xyzNuCosm[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L401">:401</a> _rand_cosmic_z         = -9999.;</td></tr>
<tr><td rowspan=2>_score_v ("std::vector<float>")</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L133">:133</a></td>
<td></td>
<td></td></tr>
<tr><td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:140</td>
<td></td>
<td></td></tr>
<tr><td>_shrPCA1CMed_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L796">:796</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L256">:256</a> float _shrPCA1CMed_2_5cm; /**&lt; Median 1Cr value of all the 5cm windows of the showers*/<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L693">:693</a> _shrPCA1CMed_2_5cm = CalcMed(_PCAWin_1Cr_2_5cm); //</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L693">:693</a> _shrPCA1CMed_2_5cm = CalcMed(_PCAWin_1Cr_2_5cm); //<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L874">:874</a> _shrPCA1CMed_2_5cm = -1;</td></tr>
<tr><td>_shrPCA1CMed_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L781">:781</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L248">:248</a> float _shrPCA1CMed_5cm; /**&lt; Median 1Cr value of all the 5cm windows of the showers*/<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L613">:613</a> _shrPCA1CMed_5cm = CalcMed(_PCAWin_1Cr_5cm); //</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L613">:613</a> _shrPCA1CMed_5cm = CalcMed(_PCAWin_1Cr_5cm); //<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L868">:868</a> _shrPCA1CMed_5cm = -1;</td></tr>
<tr><td rowspan=2>_t0Cosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L331">:331</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L206">:206</a> _t0timesVCosm_v[sillyCounter] = _t0Cosm_v[sillyCounter]*0.114; // Just multiplying for the drift velocity</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L205">:205</a> _t0Cosm_v[sillyCounter]       = (*time0).Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L394">:394</a> _t0Cosm_v[i]      = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:309</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L195">:195</a> _t0timesVCosm_v[sillyCounter] = _t0Cosm_v[sillyCounter]*0.114; // Just multiplying for the drift velocity</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L194">:194</a> _t0Cosm_v[sillyCounter]       = (*time0).Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L368">:368</a> _t0Cosm_v[i]      = -9999.;</td></tr>
<tr><td rowspan=2>_t0_nu_cosmic/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L345">:345</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L115">:115</a> Double_t _t0_nu_cosmic;                               // Time of the associated CRT hit</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L273">:273</a> _t0_nu_cosmic      = t0tags[iT].Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L407">:407</a> _t0_nu_cosmic      = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:322</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L110">:110</a> Double_t _t0_nu_cosmic;                               // Time of the associated CRT hit</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L262">:262</a> _t0_nu_cosmic      = t0tags[iT].Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L381">:381</a> _t0_nu_cosmic      = -9999.;</td></tr>
<tr><td rowspan=2>_t0_rand_cosmic/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L364">:364</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L125">:125</a> Double_t _t0_rand_cosmic;                               // Time of the associated CRT hit</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L292">:292</a> _t0_rand_cosmic      = t0tags[iT].Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L424">:424</a> _t0_rand_cosmic        = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:339</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L120">:120</a> Double_t _t0_rand_cosmic;                               // Time of the associated CRT hit</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L281">:281</a> _t0_rand_cosmic      = t0tags[iT].Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L398">:398</a> _t0_rand_cosmic        = -9999.;</td></tr>
<tr><td rowspan=2>_t0timesVCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L332">:332</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L206">:206</a> _t0timesVCosm_v[sillyCounter] = _t0Cosm_v[sillyCounter]*0.114; // Just multiplying for the drift velocity</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L206">:206</a> _t0timesVCosm_v[sillyCounter] = _t0Cosm_v[sillyCounter]*0.114; // Just multiplying for the drift velocity<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L395">:395</a> _t0timesVCosm_v[i]= -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:310</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L195">:195</a> _t0timesVCosm_v[sillyCounter] = _t0Cosm_v[sillyCounter]*0.114; // Just multiplying for the drift velocity</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L195">:195</a> _t0timesVCosm_v[sillyCounter] = _t0Cosm_v[sillyCounter]*0.114; // Just multiplying for the drift velocity<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L369">:369</a> _t0timesVCosm_v[i]= -9999.;</td></tr>
<tr><td>_trkfit/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1684">:1684</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1559">:1559</a> _trkfit = 1.;//should be: std::numeric_limits&lt;float&gt;::lowest();, but setting to 1 to make compatible with notebook implementation</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L858">:858</a> _trkfit = float(_shr_tkfit_npointsvalid)/float(_shr_tkfit_npoints);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1559">:1559</a> _trkfit = 1.;//should be: std::numeric_limits&lt;float&gt;::lowest();, but setting to 1 to make compatible with notebook implementation</td></tr>
<tr><td rowspan=2>_xEndCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L336">:336</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L210">:210</a> _xEndCosm_v[sillyCounter]     = (*t).End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L399">:399</a> _xEndCosm_v[i]=-9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:314</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L199">:199</a> _xEndCosm_v[sillyCounter]     = (*t).End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L373">:373</a> _xEndCosm_v[i]=-9999.;</td></tr>
<tr><td rowspan=2>_xStartCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L333">:333</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L207">:207</a> _xStartCosm_v[sillyCounter]   = (*t).Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L396">:396</a> _xStartCosm_v[i]=-9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:311</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L196">:196</a> _xStartCosm_v[sillyCounter]   = (*t).Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L370">:370</a> _xStartCosm_v[i]=-9999.;</td></tr>
<tr><td rowspan=2>_yEndCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L337">:337</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L211">:211</a> _yEndCosm_v[sillyCounter]     = (*t).End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L400">:400</a> _yEndCosm_v[i]=-9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:315</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L200">:200</a> _yEndCosm_v[sillyCounter]     = (*t).End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L374">:374</a> _yEndCosm_v[i]=-9999.;</td></tr>
<tr><td rowspan=2>_yStartCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L334">:334</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L208">:208</a> _yStartCosm_v[sillyCounter]   = (*t).Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L397">:397</a> _yStartCosm_v[i]=-9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:312</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L197">:197</a> _yStartCosm_v[sillyCounter]   = (*t).Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L371">:371</a> _yStartCosm_v[i]=-9999.;</td></tr>
<tr><td rowspan=2>_zEndCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L338">:338</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L212">:212</a> _zEndCosm_v[sillyCounter]     = (*t).End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L401">:401</a> _zEndCosm_v[i]=-9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:316</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L201">:201</a> _zEndCosm_v[sillyCounter]     = (*t).End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L375">:375</a> _zEndCosm_v[i]=-9999.;</td></tr>
<tr><td rowspan=2>_zStartCosm_v[_kMaxCosm]/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L335">:335</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L209">:209</a> _zStartCosm_v[sillyCounter]   = (*t).Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L398">:398</a> _zStartCosm_v[i]=-9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:313</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L198">:198</a> _zStartCosm_v[sillyCounter]   = (*t).Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L372">:372</a> _zStartCosm_v[i]=-9999.;</td></tr>
<tr><td>acpt/I</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L118">:118</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L224">:224</a> _acpt = t0_ptr_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L228">:228</a> if (fOnlyTagged &amp;&amp; (_acpt != 1) ) continue;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L229">:229</a> //if (!fOnlyTagged &amp;&amp; (_acpt != 0) ) continue;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L251">:251</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_acpt = _acpt; }</td></tr>
<tr><td>acpt_score/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L130">:130</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L172">:172</a> _acpt_score = -1; // this way we know if a MuCS track was tagged in the event</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L172">:172</a> _acpt_score = -1; // this way we know if a MuCS track was tagged in the event<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L256">:256</a> _acpt_score = _score;</td></tr>
<tr><td>all_mc_E ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L699">:699</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_distance ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L716">:716</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_endx ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L705">:705</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_endy ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L706">:706</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_endz ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L707">:707</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_mother ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L713">:713</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_pdg ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L698">:698</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_process ("std::vector< std::__cxx11::string >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L715">:715</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_px ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L709">:709</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_py ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L710">:710</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_pz ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L711">:711</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_trkid ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L714">:714</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_vx ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L701">:701</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_vy ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L702">:702</a></td>
<td></td>
<td></td></tr>
<tr><td>all_mc_vz ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L703">:703</a></td>
<td></td>
<td></td></tr>
<tr><td>all_shr_energies ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1777">:1777</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L191">:191</a> std::vector&lt;float&gt; _all_shr_energies; /** vector of energies for all showers **/</td>
<td></td></tr>
<tr><td>all_shr_hits ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1775">:1775</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L190">:190</a> std::vector&lt;int&gt; _all_shr_hits; /** vector of hits for each shower **/</td>
<td></td></tr>
<tr><td>all_trk_energies ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1778">:1778</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L210">:210</a> std::vector&lt;float&gt; _all_trk_energies; /** vector of energies for all tracks **/</td>
<td></td></tr>
<tr><td>all_trk_hits ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1776">:1776</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L209">:209</a> std::vector&lt;int&gt; _all_trk_hits; /** vector of hits for each tracks **/</td>
<td></td></tr>
<tr><td>amplitude (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L397">:397</a></td>
<td></td>
<td></td></tr>
<tr><td>anglediff_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L425">:425</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L300">:300</a> _anglediff_U = std::abs( (*secondshower_U_dir)-(*shrclusdir0) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L444">:444</a> _anglediff_U   = -9999.;</td></tr>
<tr><td>anglediff_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L424">:424</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L299">:299</a> _anglediff_V = std::abs( (*secondshower_V_dir)-(*shrclusdir1) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L443">:443</a> _anglediff_V   = -9999.;</td></tr>
<tr><td>anglediff_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L423">:423</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L298">:298</a> _anglediff_Y = std::abs( (*secondshower_Y_dir)-(*shrclusdir2) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L442">:442</a> _anglediff_Y   = -9999.;</td></tr>
<tr><td>area (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L396">:396</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_completeness ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1116">:1116</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L229">:229</a> std::vector&lt;float&gt; _backtracked_completeness;   // completeness of backtracking</td>
<td></td></tr>
<tr><td>backtracked_completeness/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L806">:806</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L149">:149</a> float _backtracked_completeness; // completeness of backtracking<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L643">:643</a> _backtracked_completeness = std::numeric_limits&lt;float&gt;::lowest(); // completeness of backtracking<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L806">:806</a> _calo_tree-&gt;Branch(&quot;backtracked_completeness&quot;, &amp;_backtracked_completeness, &quot;backtracked_completeness/f&quot;); // completeness of backtracking</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L643">:643</a> _backtracked_completeness = std::numeric_limits&lt;float&gt;::lowest(); // completeness of backtracking<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1021">:1021</a> _backtracked_completeness = completeness;</td></tr>
<tr><td>backtracked_e ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1113">:1113</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L226">:226</a> std::vector&lt;float&gt; _backtracked_e;              // energy of backtracked particle</td>
<td></td></tr>
<tr><td>backtracked_e/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L804">:804</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L147">:147</a> float _backtracked_e;            // energy of backtracked particle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L641">:641</a> _backtracked_e = std::numeric_limits&lt;float&gt;::lowest();            // energy of backtracked particle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L804">:804</a> _calo_tree-&gt;Branch(&quot;backtracked_e&quot;, &amp;_backtracked_e, &quot;backtracked_e/f&quot;);            // energy of backtracked particle</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L641">:641</a> _backtracked_e = std::numeric_limits&lt;float&gt;::lowest();            // energy of backtracked particle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1018">:1018</a> _backtracked_e = mcp.e;</td></tr>
<tr><td>backtracked_end_in_tpc/O</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L824">:824</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L646">:646</a> _backtracked_end_in_tpc = false;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1068">:1068</a> _backtracked_end_in_tpc = true;</td></tr>
<tr><td>backtracked_end_process (object)</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L823">:823</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L645">:645</a> _backtracked_end_process = &quot;&quot;;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1060">:1060</a> _backtracked_end_process = mcp.EndProcess();</td></tr>
<tr><td>backtracked_idx ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1107">:1107</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L223">:223</a> // std::vector&lt;int&gt;   _backtracked_idx;    // index of PFP [key]</td>
<td></td></tr>
<tr><td>backtracked_overlay_purity ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1117">:1117</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L230">:230</a> std::vector&lt;float&gt; _backtracked_overlay_purity; // purity of overlay</td>
<td></td></tr>
<tr><td>backtracked_overlay_purity/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L807">:807</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L150">:150</a> float _backtracked_overlay_purity; // purity of overlay<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L644">:644</a> _backtracked_overlay_purity = std::numeric_limits&lt;float&gt;::lowest(); // purity of overlay<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L807">:807</a> _calo_tree-&gt;Branch(&quot;backtracked_overlay_purity&quot;, &amp;_backtracked_overlay_purity, &quot;backtracked_overlay_purity/f&quot;); // purity of overlay</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L644">:644</a> _backtracked_overlay_purity = std::numeric_limits&lt;float&gt;::lowest(); // purity of overlay<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1022">:1022</a> _backtracked_overlay_purity = overlay_purity;</td></tr>
<tr><td>backtracked_pdg ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1112">:1112</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L225">:225</a> std::vector&lt;int&gt;   _backtracked_pdg;            // PDG code of backtracked particle</td>
<td></td></tr>
<tr><td>backtracked_pdg/I</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L803">:803</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L146">:146</a> int _backtracked_pdg;            // PDG code of backtracked particle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L640">:640</a> _backtracked_pdg = std::numeric_limits&lt;int&gt;::lowest();            // PDG code of backtracked particle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L803">:803</a> _calo_tree-&gt;Branch(&quot;backtracked_pdg&quot;, &amp;_backtracked_pdg, &quot;backtracked_pdg/I&quot;);            // PDG code of backtracked particle</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L640">:640</a> _backtracked_pdg = std::numeric_limits&lt;int&gt;::lowest();            // PDG code of backtracked particle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1013">:1013</a> _backtracked_pdg = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1019">:1019</a> _backtracked_pdg = mcp.pdg;</td></tr>
<tr><td>backtracked_purity ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1115">:1115</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L228">:228</a> std::vector&lt;float&gt; _backtracked_purity;         // purity of backtracking</td>
<td></td></tr>
<tr><td>backtracked_purity/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L805">:805</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L148">:148</a> float _backtracked_purity;       // purity of backtracking<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L642">:642</a> _backtracked_purity = std::numeric_limits&lt;float&gt;::lowest();       // purity of backtracking<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L805">:805</a> _calo_tree-&gt;Branch(&quot;backtracked_purity&quot;, &amp;_backtracked_purity, &quot;backtracked_purity/f&quot;);       // purity of backtracking</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L642">:642</a> _backtracked_purity = std::numeric_limits&lt;float&gt;::lowest();       // purity of backtracking<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1020">:1020</a> _backtracked_purity = purity;</td></tr>
<tr><td>backtracked_px ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1119">:1119</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_py ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1120">:1120</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_pz ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1121">:1121</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_U ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1133">:1133</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_U/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L819">:819</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L662">:662</a> _backtracked_sce_start_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1050">:1050</a> _backtracked_sce_start_U = searchingfornues::YZtoPlanecoordinate(reco_st[1], reco_st[2], 0);</td></tr>
<tr><td>backtracked_sce_start_V ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1134">:1134</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_V/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L820">:820</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L663">:663</a> _backtracked_sce_start_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1051">:1051</a> _backtracked_sce_start_V = searchingfornues::YZtoPlanecoordinate(reco_st[1], reco_st[2], 1);</td></tr>
<tr><td>backtracked_sce_start_Y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1135">:1135</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_Y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L821">:821</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L664">:664</a> _backtracked_sce_start_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1052">:1052</a> _backtracked_sce_start_Y = searchingfornues::YZtoPlanecoordinate(reco_st[1], reco_st[2], 2);</td></tr>
<tr><td>backtracked_sce_start_x ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1130">:1130</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L816">:816</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L659">:659</a> _backtracked_sce_start_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1046">:1046</a> _backtracked_sce_start_x = reco_st[0];</td></tr>
<tr><td>backtracked_sce_start_y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1131">:1131</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L817">:817</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L660">:660</a> _backtracked_sce_start_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1047">:1047</a> _backtracked_sce_start_y = reco_st[1];</td></tr>
<tr><td>backtracked_sce_start_z ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1132">:1132</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_sce_start_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L818">:818</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L661">:661</a> _backtracked_sce_start_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1048">:1048</a> _backtracked_sce_start_z = reco_st[2];</td></tr>
<tr><td>backtracked_start_U ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1127">:1127</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_U/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L813">:813</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L656">:656</a> _backtracked_start_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1032">:1032</a> _backtracked_start_U = searchingfornues::YZtoPlanecoordinate(mcp.start_y, mcp.start_z, 0);</td></tr>
<tr><td>backtracked_start_V ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1128">:1128</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_V/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L814">:814</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L657">:657</a> _backtracked_start_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1033">:1033</a> _backtracked_start_V = searchingfornues::YZtoPlanecoordinate(mcp.start_y, mcp.start_z, 1);</td></tr>
<tr><td>backtracked_start_Y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1129">:1129</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_Y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L815">:815</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L658">:658</a> _backtracked_start_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1034">:1034</a> _backtracked_start_Y = searchingfornues::YZtoPlanecoordinate(mcp.start_y, mcp.start_z, 2);</td></tr>
<tr><td>backtracked_start_t ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1126">:1126</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_t/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L812">:812</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L655">:655</a> _backtracked_start_t = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1030">:1030</a> _backtracked_start_t = mcp.start_t;</td></tr>
<tr><td>backtracked_start_x ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1123">:1123</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L809">:809</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L652">:652</a> _backtracked_start_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1027">:1027</a> _backtracked_start_x = mcp.start_x;</td></tr>
<tr><td>backtracked_start_y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1124">:1124</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L810">:810</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L653">:653</a> _backtracked_start_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1028">:1028</a> _backtracked_start_y = mcp.start_y;</td></tr>
<tr><td>backtracked_start_z ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1125">:1125</a></td>
<td></td>
<td></td></tr>
<tr><td>backtracked_start_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L811">:811</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L654">:654</a> _backtracked_start_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1029">:1029</a> _backtracked_start_z = mcp.start_z;</td></tr>
<tr><td rowspan=2>backtracked_tid ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1108">:1108</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L224">:224</a> // std::vector&lt;int&gt;   _backtracked_tid;    // TrackID of backtracked MCParticle<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L227">:227</a> std::vector&lt;int&gt;   _backtracked_tid;            // track-id of backtracked particle</td>
<td></td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1114</td>
<td></td>
<td></td></tr>
<tr><td>baseline/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1023">:1023</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L188">:188</a> double _baseline;        /**&lt; distance of the decay to uboone origin */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1239">:1239</a> _baseline     = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1456">:1456</a> _baseline  = baseline_vec.Mag()/100.0;</td></tr>
<tr><td>bdt_bkg_0p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L422">:422</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L397">:397</a> _bdt_bkg_0p = *out_result_bkg_0p;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L441">:441</a> _bdt_bkg_0p    = -9999.;</td></tr>
<tr><td>bdt_cosmic/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L417">:417</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L264">:264</a> _bdt_cosmic    = *out_result_cosmic   ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L436">:436</a> _bdt_cosmic    = 9999.;</td></tr>
<tr><td>bdt_ext/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L416">:416</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L256">:256</a> _bdt_ext       = *out_result_ext      ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L435">:435</a> _bdt_ext       = 9999.;</td></tr>
<tr><td>bdt_global/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L418">:418</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L286">:286</a> _bdt_global    = *out_result_global   ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L437">:437</a> _bdt_global    = 9999.;</td></tr>
<tr><td>bdt_global/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L419">:419</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L190">:190</a> if (trigger_path_names.at(itp)==&quot;antibdt&quot;) _pass_antibdt_filter = trigRes-&gt;at(itp).accept();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L438">:438</a> _pass_antibdt_filter = -9999;</td></tr>
<tr><td>bdt_nonpi0_np/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L421">:421</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L347">:347</a> _bdt_nonpi0_np   = *out_result_nonpi0_np  ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L440">:440</a> _bdt_nonpi0_np = -9999.;</td></tr>
<tr><td>bdt_nuNCpi0/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L413">:413</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L232">:232</a> _bdt_nuNCpi0   = *out_result_nuNCpi0  ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L432">:432</a> _bdt_nuNCpi0   = 9999.;</td></tr>
<tr><td>bdt_numuCC/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L415">:415</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L248">:248</a> _bdt_numuCC    = *out_result_numuCC   ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L434">:434</a> _bdt_numuCC    = 9999.;</td></tr>
<tr><td>bdt_numuCCpi0/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L414">:414</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L240">:240</a> _bdt_numuCCpi0 = *out_result_numuCCpi0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L433">:433</a> _bdt_numuCCpi0 = 9999.;</td></tr>
<tr><td>bdt_pi0_np/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L420">:420</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L339">:339</a> _bdt_pi0_np = *out_result_pi0_np;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L439">:439</a> _bdt_pi0_np    = -9999.;</td></tr>
<tr><td>best_acpt/I</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L131">:131</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L251">:251</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_acpt = _acpt; }</td></tr>
<tr><td>best_cosmic_flashmatch_score/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L391">:391</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L360">:360</a> if (fmscore &lt; _best_cosmic_flashmatch_score) { _best_cosmic_flashmatch_score = fmscore; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L411">:411</a> _best_cosmic_flashmatch_score = 1e6;</td></tr>
<tr><td>best_mucs/I</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L138">:138</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L285">:285</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_mucs = _mucs; }</td></tr>
<tr><td>best_obviouscosmic_flashmatch_score/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L392">:392</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L337">:337</a> if ( fmscore&gt;-1. &amp;&amp; fmscore &lt; _best_obviouscosmic_flashmatch_score ) _best_obviouscosmic_flashmatch_score = fmscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L412">:412</a> _best_obviouscosmic_flashmatch_score = 1e6;</td></tr>
<tr><td rowspan=3>best_score/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L129">:129</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L171">:171</a> _best_score = 10000.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L251">:251</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_acpt = _acpt; }</td></tr>
<tr><td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:136</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L178">:178</a> _best_score = 10000.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L285">:285</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_mucs = _mucs; }</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc:113</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L151">:151</a> _best_score = 1e5;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L220">:220</a> _best_score = _score;</td></tr>
<tr><td>btmom/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L149">:149</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L188">:188</a> _btmom = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L417">:417</a> _btmom = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L421">:421</a> _btmom = Gamma_v.at(btpartidx).e;</td></tr>
<tr><td>btpdg/I</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L148">:148</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L99">:99</a> int _btpdg, _btshrpdg; // PDG of backtracked particle</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L187">:187</a> _btpdg  = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L416">:416</a> _btpdg = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L420">:420</a> _btpdg = Gamma_v.at(btpartidx).pdg;</td></tr>
<tr><td>btshrmom/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L151">:151</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L198">:198</a> _btshrmom = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L339">:339</a> _btshrmom = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L344">:344</a> _btshrmom = Gamma_v.at(btpartidx).e;</td></tr>
<tr><td>btshrpdg/I</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L150">:150</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L99">:99</a> int _btpdg, _btshrpdg; // PDG of backtracked particle</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L197">:197</a> _btshrpdg = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L338">:338</a> _btshrpdg = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L343">:343</a> _btshrpdg = Gamma_v.at(btpartidx).pdg;</td></tr>
<tr><td>category/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1110">:1110</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L151">:151</a> int _category; // event category</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L925">:925</a> _category = k_outfv;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L933">:933</a> _category = k_nu_e_cc0pinp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L937">:937</a> _category = k_nu_e_cc0pi0p;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L941">:941</a> _category = k_nu_e_other;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L948">:948</a> _category = k_nc;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L952">:952</a> _category = k_nc_pi0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L962">:962</a> _category = k_nu_mu_pi0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L966">:966</a> _category = k_nu_mu_other;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L973">:973</a> _category = k_nc;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L977">:977</a> _category = k_nc_pi0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L983">:983</a> _category = k_cosmic;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L988">:988</a> _category = k_data;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1252">:1252</a> _category = 0;</td></tr>
<tr><td>ccnc/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1011">:1011</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L178">:178</a> int _ccnc;             /**&lt; CC or NC tag from GENIE */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1227">:1227</a> _ccnc = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1470">:1470</a> _ccnc = neutrino.CCNC();</td></tr>
<tr><td>centerY/F</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L326">:326</a></td>
<td></td>
<td></td></tr>
<tr><td>centerZ/F</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L327">:327</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>charge/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L173">:173</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L136">:136</a> _charge = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L399">:399</a> _charge = 0.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L417">:417</a> _charge += hit-&gt;Integral();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:153</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L190">:190</a> _charge = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L383">:383</a> _charge = 0.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L396">:396</a> _charge += hit-&gt;Integral();</td></tr>
<tr><td>clspur/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L138">:138</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L355">:355</a> _clspur = CLSmatch.second;</td></tr>
<tr><td>clspur1/F</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L146">:146</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L120">:120</a> _clspur1 = _clspur2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L403">:403</a> _pfppur1 = _clspur1 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L407">:407</a> _clspur1 = CLSmatch1.second / _hitcls1;</td></tr>
<tr><td>clspur2/F</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L151">:151</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L120">:120</a> _clspur1 = _clspur2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L425">:425</a> _pfppur2 = _clspur2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L429">:429</a> _clspur2 = CLSmatch2.second / _hitcls2;</td></tr>
<tr><td rowspan=2>clus_tmax/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L182">:182</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L395">:395</a> _clus_tmax = clus.EndTick()   * _time2cm;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:163</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L379">:379</a> _clus_tmax = clus.EndTick()   * _time2cm;</td></tr>
<tr><td rowspan=2>clus_tmin/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L181">:181</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L394">:394</a> _clus_tmin = clus.StartTick() * _time2cm;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:162</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L378">:378</a> _clus_tmin = clus.StartTick() * _time2cm;</td></tr>
<tr><td rowspan=2>contained_fraction/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1836">:1836</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L338">:338</a> float _contained_fraction;     /**&lt; Fraction of hits of the PFParticles contained in the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1380">:1380</a> _contained_fraction = ((float)(_trk_hits_tot + _shr_hits_tot)) / (_trk_hits_tot + _shr_hits_tot + _hits_outfv);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1621">:1621</a> _contained_fraction = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1027</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L215">:215</a> float _contained_fraction; /**&lt; Fraction of hits of the PFParticles contained in the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L793">:793</a> _contained_fraction = ((float)(_trk_hits_tot + _shr_hits_tot)) / (_trk_hits_tot + _shr_hits_tot + _hits_outfv);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L917">:917</a> _contained_fraction = 0;</td></tr>
<tr><td>contained_sps_ratio/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L280">:280</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L272">:272</a> contained_sps_ratio = sps_fv / ((float) sps_all);</td></tr>
<tr><td>cosmic_centerX_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L395">:395</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_centerY_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L396">:396</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_centerZ_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L397">:397</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_flashmatch_score_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L393">:393</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_isclear_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L401">:401</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_nhits_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L399">:399</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_nunhits_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L400">:400</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_topological_score_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L394">:394</a></td>
<td></td>
<td></td></tr>
<tr><td>cosmic_totalCharge_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L398">:398</a></td>
<td></td>
<td></td></tr>
<tr><td>crthitpe/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1102">:1102</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L218">:218</a> float _crthitpe; /**&lt; pe associated to CRT hit */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L567">:567</a> _crthitpe = crtveto_h-&gt;at(0).first-&gt;peshit;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1273">:1273</a> _crthitpe = 0;</td></tr>
<tr><td>crtveto/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1101">:1101</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L217">:217</a> int _crtveto;    /**&lt; is the event vetoed by the CRT Veto? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L565">:565</a> _crtveto = crtveto_h-&gt;size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1272">:1272</a> _crtveto = 0;</td></tr>
<tr><td>dedx1_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L410">:410</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L317">:317</a> _dedx1_U    = shr1-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L634">:634</a> _dedx1_U = -1;</td></tr>
<tr><td>dedx1_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L404">:404</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L315">:315</a> _dedx1_V    = shr1-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L630">:630</a> _dedx1_V = -1;</td></tr>
<tr><td>dedx1_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L398">:398</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L313">:313</a> _dedx1_Y    = shr1-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L626">:626</a> _dedx1_Y = -1;</td></tr>
<tr><td>dedx1_fit_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L412">:412</a></td>
<td></td>
<td></td></tr>
<tr><td>dedx1_fit_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L406">:406</a></td>
<td></td>
<td></td></tr>
<tr><td>dedx1_fit_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L400">:400</a></td>
<td></td>
<td></td></tr>
<tr><td>dedx2_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L411">:411</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L337">:337</a> _dedx2_U   = shr2-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L635">:635</a> _dedx2_U = -1;</td></tr>
<tr><td>dedx2_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L405">:405</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L335">:335</a> _dedx2_V   = shr2-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L631">:631</a> _dedx2_V = -1;</td></tr>
<tr><td>dedx2_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L399">:399</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L333">:333</a> _dedx2_Y   = shr2-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L627">:627</a> _dedx2_Y = -1;</td></tr>
<tr><td>dedx2_fit_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L413">:413</a></td>
<td></td>
<td></td></tr>
<tr><td>dedx2_fit_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L407">:407</a></td>
<td></td>
<td></td></tr>
<tr><td>dedx2_fit_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L401">:401</a></td>
<td></td>
<td></td></tr>
<tr><td>dedx_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L902">:902</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1234">:1234</a> _dedx_u = searchingfornues::GetdEdxfromdQdx(_dqdx_u, _x_u, _y_u, _z_u, 2.1, fADCtoE[plane]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1238">:1238</a> _dedx_u = calo-&gt;dEdx();</td></tr>
<tr><td>dedx_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L903">:903</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1261">:1261</a> _dedx_v = searchingfornues::GetdEdxfromdQdx(_dqdx_v, _x_v, _y_v, _z_v, 2.1, fADCtoE[plane]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1265">:1265</a> _dedx_v = calo-&gt;dEdx();</td></tr>
<tr><td>dedx_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L904">:904</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1288">:1288</a> _dedx_y = searchingfornues::GetdEdxfromdQdx(_dqdx_y, _x_y, _y_y, _z_y, 2.1, fADCtoE[plane]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1292">:1292</a> _dedx_y = calo-&gt;dEdx();</td></tr>
<tr><td>dir_x_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L926">:926</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_x_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L927">:927</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_x_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L928">:928</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_y_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L930">:930</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_y_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L931">:931</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_y_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L932">:932</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_z_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L934">:934</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_z_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L935">:935</a></td>
<td></td>
<td></td></tr>
<tr><td>dir_z_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L936">:936</a></td>
<td></td>
<td></td></tr>
<tr><td>dmc_boundary ("std::vector < std::vector < double > >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L295">:295</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L83">:83</a> std::vector&lt;std::vector&lt;double&gt;&gt; _dmc_boundary;  // smallest distance between any MCParticle and each boundary</td>
<td></td></tr>
<tr><td>dot1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L394">:394</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L311">:311</a> _dot1       = vtxcompat1.first;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L620">:620</a> _dot1 = -1;</td></tr>
<tr><td>dot2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L395">:395</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L331">:331</a> _dot2      = vtxcompat2.first;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L621">:621</a> _dot2 = -1;</td></tr>
<tr><td>dqdx_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L898">:898</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1216">:1216</a> _dqdx_u = calo-&gt;dQdx();</td></tr>
<tr><td>dqdx_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L899">:899</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1243">:1243</a> _dqdx_v = calo-&gt;dQdx();</td></tr>
<tr><td>dqdx_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L900">:900</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1270">:1270</a> _dqdx_y = calo-&gt;dQdx();</td></tr>
<tr><td>dshr_boundary ("std::vector < std::vector < double > >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L294">:294</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L98">:98</a> std::vector&lt;std::vector&lt;double&gt;&gt; _dshr_boundary; // smallest distance between any shower start point and each boundary</td>
<td></td></tr>
<tr><td>dshr_x_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L285">:285</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L89">:89</a> std::vector&lt;double&gt; _dshr_x_boundary; // smallest distance between any shower start point and x boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L264">:264</a> _dshr_x_boundary = _dshr_boundary[0];</td></tr>
<tr><td>dshr_y_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L286">:286</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L90">:90</a> std::vector&lt;double&gt; _dshr_y_boundary; // smallest distance between any shower start point and y boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L265">:265</a> _dshr_y_boundary = _dshr_boundary[1];</td></tr>
<tr><td>dshr_z_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L287">:287</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L91">:91</a> std::vector&lt;double&gt; _dshr_z_boundary; // smallest distance between any shower start point and z boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L266">:266</a> _dshr_z_boundary = _dshr_boundary[2];</td></tr>
<tr><td>dtrk/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L279">:279</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L81">:81</a> float _dtrk; // smallest distance between any track start/end point and any boundary</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L166">:166</a> _dtrk = 1e3;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L244">:244</a> _dtrk = dstrt;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L248">:248</a> _dtrk = dend;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L304">:304</a> _dtrk = std::numeric_limits&lt;int&gt;::max();</td></tr>
<tr><td>dtrk_boundary ("std::vector < std::vector < double > >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L292">:292</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L84">:84</a> std::vector&lt;std::vector&lt;double&gt;&gt; _dtrk_boundary; // smallest distance between any track start/end point and each boundary</td>
<td></td></tr>
<tr><td>dtrk_x_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L282">:282</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L85">:85</a> std::vector&lt;double&gt; _dtrk_x_boundary;            // smallest distance between any track start/end point and x boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L252">:252</a> _dtrk_x_boundary = _dtrk_boundary[0];</td></tr>
<tr><td>dtrk_y_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L283">:283</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L86">:86</a> std::vector&lt;double&gt; _dtrk_y_boundary;            // smallest distance between any track start/end point and y boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L253">:253</a> _dtrk_y_boundary = _dtrk_boundary[1];</td></tr>
<tr><td>dtrk_z_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L284">:284</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L87">:87</a> std::vector&lt;double&gt; _dtrk_z_boundary;            // smallest distance between any track start/end point and z boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L254">:254</a> _dtrk_z_boundary = _dtrk_boundary[2];</td></tr>
<tr><td>dvtx/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L278">:278</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L80">:80</a> float _dvtx; // smallest distance between vertex and any boundary</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L165">:165</a> _dvtx = 1e3;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L208">:208</a> _dvtx = DistFiducial(nuvtx.X(), nuvtx.Y(), nuvtx.Z());<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L303">:303</a> _dvtx = std::numeric_limits&lt;int&gt;::max();</td></tr>
<tr><td>dvtx_boundary ("std::vector < std::vector < double > >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L293">:293</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L97">:97</a> std::vector&lt;std::vector&lt;double&gt;&gt; _dvtx_boundary; // smallest distance between the neutrino vertex and each boundary</td>
<td></td></tr>
<tr><td>dvtx_x_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L288">:288</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L93">:93</a> std::vector&lt;double&gt; _dvtx_x_boundary; // smallest distance between the neutrino vertex and x boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L210">:210</a> _dvtx_x_boundary = _dvtx_boundary[0];</td></tr>
<tr><td>dvtx_y_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L289">:289</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L94">:94</a> std::vector&lt;double&gt; _dvtx_y_boundary; // smallest distance between the neutrino vertex and y boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L211">:211</a> _dvtx_y_boundary = _dvtx_boundary[1];</td></tr>
<tr><td>dvtx_z_boundary ("std::vector < double >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ContainmentAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L290">:290</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L95">:95</a> std::vector&lt;double&gt; _dvtx_z_boundary; // smallest distance between the neutrino vertex and z boundaries</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ContainmentAnalysis_tool.cc#L212">:212</a> _dvtx_z_boundary = _dvtx_boundary[2];</td></tr>
<tr><td>eigendot/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L165">:165</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L201">:201</a> _eigenratio = _eigendot = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L412">:412</a> _eigendot = EigenDot(_plane, ShowerDir1, eigenVec(0,0), eigenVec(0,1));</td></tr>
<tr><td>eigenratio/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L164">:164</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L201">:201</a> _eigenratio = _eigendot = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L409">:409</a> _eigenratio = eigenVal(0) / eigenVal(1);</td></tr>
<tr><td>elec_c/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1068">:1068</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L197">:197</a> float _elec_e, _elec_p, _elec_c;    /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L860">:860</a> _elec_c = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1283">:1283</a> _elec_c = 0;</td></tr>
<tr><td rowspan=3>elec_e/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L166">:166</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L782">:782</a> _elec_e = part.Momentum(0).E();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1067</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L197">:197</a> float _elec_e, _elec_p, _elec_c;    /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1281">:1281</a> _elec_e = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1559">:1559</a> _elec_e = part.Momentum(0).E();</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:84</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L118">:118</a> _elec_e = lep.Trajectory().E(0);</td></tr>
<tr><td>elec_p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1069">:1069</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L197">:197</a> float _elec_e, _elec_p, _elec_c;    /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L859">:859</a> _elec_p = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1282">:1282</a> _elec_p = 0;</td></tr>
<tr><td>elec_px/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1073">:1073</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L199">:199</a> float _elec_px, _elec_py, _elec_pz; /**&lt; electron momentum vector [normalized] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1287">:1287</a> _elec_px = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1634">:1634</a> _elec_px = mcp.Px();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1639">:1639</a> _elec_px /= elecmom;</td></tr>
<tr><td>elec_py/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1074">:1074</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L199">:199</a> float _elec_px, _elec_py, _elec_pz; /**&lt; electron momentum vector [normalized] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1288">:1288</a> _elec_py = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1635">:1635</a> _elec_py = mcp.Py();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1640">:1640</a> _elec_py /= elecmom;</td></tr>
<tr><td>elec_pz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1075">:1075</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L199">:199</a> float _elec_px, _elec_py, _elec_pz; /**&lt; electron momentum vector [normalized] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1289">:1289</a> _elec_pz = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1636">:1636</a> _elec_pz = mcp.Pz();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1641">:1641</a> _elec_pz /= elecmom;</td></tr>
<tr><td>elec_vx/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1070">:1070</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L198">:198</a> float _elec_vx, _elec_vy, _elec_vz; /**&lt; electron vertex. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1284">:1284</a> _elec_vx = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1630">:1630</a> _elec_vx = mcp.Vx();</td></tr>
<tr><td>elec_vy/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1071">:1071</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L198">:198</a> float _elec_vx, _elec_vy, _elec_vz; /**&lt; electron vertex. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1285">:1285</a> _elec_vy = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1631">:1631</a> _elec_vy = mcp.Vy();</td></tr>
<tr><td>elec_vz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1072">:1072</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L198">:198</a> float _elec_vx, _elec_vy, _elec_vz; /**&lt; electron vertex. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1286">:1286</a> _elec_vz = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1632">:1632</a> _elec_vz = mcp.Vz();</td></tr>
<tr><td>elecclusters_U_N/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1826">:1826</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1323">:1323</a> _elecclusters_U_N       += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1554">:1554</a> _elecclusters_U_N = 0;</td></tr>
<tr><td>elecclusters_U_charge/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1822">:1822</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1322">:1322</a> _elecclusters_U_charge  += charge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1550">:1550</a> _elecclusters_U_charge = 0;</td></tr>
<tr><td>elecclusters_V_N/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1827">:1827</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1327">:1327</a> _elecclusters_V_N       += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1555">:1555</a> _elecclusters_V_N = 0;</td></tr>
<tr><td>elecclusters_V_charge/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1823">:1823</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1326">:1326</a> _elecclusters_V_charge  += charge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1551">:1551</a> _elecclusters_V_charge = 0;</td></tr>
<tr><td>elecclusters_Y_N/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1828">:1828</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1331">:1331</a> _elecclusters_Y_N       += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1556">:1556</a> _elecclusters_Y_N = 0;</td></tr>
<tr><td>elecclusters_Y_charge/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1824">:1824</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1330">:1330</a> _elecclusters_Y_charge  += charge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1552">:1552</a> _elecclusters_Y_charge = 0;</td></tr>
<tr><td rowspan=2>elecenergy/F</td>
<td>_event_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L171">:171</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L196">:196</a> _elecenergy = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L267">:267</a> if (mcs.PdgCode() == 11) { _elecenergy = mcs.Start().Momentum().E(); }</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:161</td>
<td></td>
<td></td></tr>
<tr><td>endmuonmichel/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1205">:1205</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L214">:214</a> float _endmuonmichel;        /**&lt; End muon Michel electron energy */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1311">:1311</a> _endmuonmichel = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1676">:1676</a> _endmuonmichel = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1735">:1735</a> _endmuonmichel = mcp.Momentum(0).E();</td></tr>
<tr><td>endmuonprocess (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1203">:1203</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L213">:213</a> std::string _endmuonprocess; /**&lt; End muon process name */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1310">:1310</a> _endmuonprocess = &quot;&quot;;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1675">:1675</a> _endmuonprocess = &quot;&quot;;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1706">:1706</a> _endmuonprocess = mcp.EndProcess();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1734">:1734</a> _endmuonprocess = mcp.Process();</td></tr>
<tr><td>energy/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L136">:136</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L89">:89</a> float _energy; // proton KE [MeV]</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L353">:353</a> _energy = PFPmatch.first;</td></tr>
<tr><td>energy1/F</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L144">:144</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L89">:89</a> float _energy1, _energy2; // proton KE [MeV]</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L119">:119</a> _energy1 = _energy2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L400">:400</a> _energy1 = PFPmatch1.first;</td></tr>
<tr><td>energy1_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L408">:408</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L316">:316</a> _energy1_U  = shr1-&gt;Energy()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L632">:632</a> _energy1_U = -1;</td></tr>
<tr><td>energy1_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L402">:402</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L314">:314</a> _energy1_V  = shr1-&gt;Energy()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L628">:628</a> _energy1_V = -1;</td></tr>
<tr><td>energy1_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L396">:396</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L312">:312</a> _energy1_Y  = shr1-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L624">:624</a> _energy1_Y = -1;</td></tr>
<tr><td>energy2/F</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L149">:149</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L89">:89</a> float _energy1, _energy2; // proton KE [MeV]</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L119">:119</a> _energy1 = _energy2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L422">:422</a> _energy2 = PFPmatch2.first;</td></tr>
<tr><td>energy2_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L409">:409</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L336">:336</a> _energy2_U = shr2-&gt;Energy()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L633">:633</a> _energy2_U = -1;</td></tr>
<tr><td>energy2_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L403">:403</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L334">:334</a> _energy2_V = shr2-&gt;Energy()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L629">:629</a> _energy2_V = -1;</td></tr>
<tr><td>energy2_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L397">:397</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L332">:332</a> _energy2_Y = shr2-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L625">:625</a> _energy2_Y = -1;</td></tr>
<tr><td>eta_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1098">:1098</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L211">:211</a> float _eta_e;                       /**&lt; energy of MC eta */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1301">:1301</a> _eta_e = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1524">:1524</a> _eta_e = part.Momentum(0).E();</td></tr>
<tr><td>event/I</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L324">:324</a></td>
<td></td>
<td></td></tr>
<tr><td>evgamnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L392">:392</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L287">:287</a> evgamnhits = ngamhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L429">:429</a> evgamnhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evlepnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L387">:387</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L282">:282</a> evlepnhits = nlephits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L424">:424</a> evlepnhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evneunhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L391">:391</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L286">:286</a> evneunhits = nneuhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L428">:428</a> evneunhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1143">:1143</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L253">:253</a> int evnhits;                     // number of hits in event</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L571">:571</a> evnhits = inputHits-&gt;size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1344">:1344</a> evnhits = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>evnunhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L386">:386</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L281">:281</a> evnunhits = nlephits + nprohits + npi1hits + npi0hits + nneuhits + ngamhits + nothhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L300">:300</a> origevnunhits = evnunhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L423">:423</a> evnunhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evothnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L393">:393</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L288">:288</a> evothnhits = nothhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L430">:430</a> evothnhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evpi0nhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L390">:390</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L285">:285</a> evpi0nhits = npi0hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L427">:427</a> evpi0nhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evpi1nhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L389">:389</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L284">:284</a> evpi1nhits = npi1hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L426">:426</a> evpi1nhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>evpronhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L388">:388</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L283">:283</a> evpronhits = nprohits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L425">:425</a> evpronhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td rowspan=10>evt/I</td>
<td>EventWeights</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L498">:498</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L154">:154</a> _evt = evt.event();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L592">:592</a> _evt = -1;</td></tr>
<tr><td>NeutrinoSelectionFilter</td>
<td>Selection/NeutrinoSelectionFilter_module.cc:171</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L212">:212</a> _evt = e.event();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L403">:403</a> _evt = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc:325</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L101">:101</a> int   _run, _sub, _evt;       // event info</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L163">:163</a> _evt = e.event();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L316">:316</a> _evt     = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc:141</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L116">:116</a> _evt = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L171">:171</a> _evt = e.event();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc:163</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L202">:202</a> _evt = e.event();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc:133</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L157">:157</a> _evt = e.event();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:143</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L212">:212</a> _evt = e.event();</td></tr>
<tr><td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:135</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L157">:157</a> _evt = e.event();</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc:116</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L150">:150</a> _evt = e.event();</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:119</td>
<td></td>
<td></td></tr>
<tr><td>evt/i</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L787">:787</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L345">:345</a> _evt = e.event();</td></tr>
<tr><td rowspan=2>extra_energy_y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1796">:1796</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L344">:344</a> float _extra_energy_y;      /**&lt; Total energy of the unclustered hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L514">:514</a> _extra_energy_y += 1.01 * slhit-&gt;Integral() * 238 * 23.6e-6 / 0.6 / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1367">:1367</a> _extra_energy_y -= (_trk_energy_hits_tot + _shr_energy_tot);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1618">:1618</a> _extra_energy_y = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1008</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L220">:220</a> float _extra_energy_y; /**&lt; Total energy of the unclustered hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L367">:367</a> _extra_energy_y += 1.01 * slhit-&gt;Integral() * 238 * 23.6e-6 / 0.6 / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L783">:783</a> _extra_energy_y -= (_trk_energy_hits_tot + _shr_energy_tot);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L914">:914</a> _extra_energy_y = 0;</td></tr>
<tr><td>filter_antibdt/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L156">:156</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L128">:128</a> if (trigger_path_names.at(itp)==&quot;antibdt&quot;) { _filter_antibdt     = trigRes-&gt;at(itp).accept(); }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L171">:171</a> _filter_antibdt = 0;</td></tr>
<tr><td>filter_ccinclusive/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L159">:159</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L127">:127</a> if (trigger_path_names.at(itp)==&quot;NuCC&quot;)    { _filter_ccinclusive = trigRes-&gt;at(itp).accept(); }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L172">:172</a> _filter_ccinclusive = 0;</td></tr>
<tr><td>filter_ncpi0/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L157">:157</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L129">:129</a> if (trigger_path_names.at(itp)==&quot;ncpi0&quot;)   { _filter_ncpi0       = trigRes-&gt;at(itp).accept(); }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L173">:173</a> _filter_ncpi0 = 0;</td></tr>
<tr><td>filter_pi0/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L158">:158</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L130">:130</a> if (trigger_path_names.at(itp)==&quot;pi0&quot;)     { _filter_pi0         = trigRes-&gt;at(itp).accept(); }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventFilter_tool.cc#L174">:174</a> _filter_pi0 = 0;</td></tr>
<tr><td rowspan=2>flash_pe/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L376">:376</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L234">:234</a> _flash_pe    = flash.TotalPE();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L422">:422</a> _flash_pe   = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc:249</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L186">:186</a> _flash_pe    = flash.TotalPE();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L273">:273</a> _flash_pe   = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>flash_pe_calib/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L250">:250</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L207">:207</a> _flash_pe_calib = flash.TotalPE();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L274">:274</a> _flash_pe_calib   = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>flash_pe_calib_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L257">:257</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L209">:209</a> _flash_pe_calib_v[pmt] = flash.PE(pmt);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L247">:247</a> _flash_pe_calib_v = std::vector&lt;float&gt;(32,0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L279">:279</a> _flash_pe_calib_v = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td rowspan=2>flash_pe_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L377">:377</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L94">:94</a> std::vector&lt;float&gt; _flash_pe_v; //* reconstructed PE spectrum across PMT array *//</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L323">:323</a> _flash_pe_v = beamFlash.m_peSpectrum;</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc:256</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L193">:193</a> _flash_pe_v[pmt] = flash.PE(pmt);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L246">:246</a> _flash_pe_v = std::vector&lt;float&gt;(32,0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L278">:278</a> _flash_pe_v = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td rowspan=2>flash_time/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L379">:379</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L235">:235</a> _flash_time  = flash.Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L423">:423</a> _flash_time = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc:251</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L187">:187</a> _flash_time  = flash.Time();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L275">:275</a> _flash_time = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>flash_timewidth/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L382">:382</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L238">:238</a> _flash_timewidth = flash.TimeWidth();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L426">:426</a> _flash_timewidth = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>flash_y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L380">:380</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L236">:236</a> _flash_y = flash.YCenter();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L424">:424</a> _flash_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>flash_ycenter/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L253">:253</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L190">:190</a> _flash_ycenter = flash.YCenter();</td></tr>
<tr><td rowspan=2>flash_ywidth/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L383">:383</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L239">:239</a> _flash_ywidth = flash.YWidth();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L427">:427</a> _flash_ywidth = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc:255</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L191">:191</a> _flash_ywidth  = flash.YWidth();</td></tr>
<tr><td>flash_z/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L381">:381</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L237">:237</a> _flash_z = flash.ZCenter();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L425">:425</a> _flash_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>flash_zcenter/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L252">:252</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L188">:188</a> _flash_zcenter = flash.ZCenter();</td></tr>
<tr><td rowspan=2>flash_zwidth/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L384">:384</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L240">:240</a> _flash_zwidth = flash.ZWidth();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L428">:428</a> _flash_zwidth = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc:254</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L189">:189</a> _flash_zwidth  = flash.ZWidth();</td></tr>
<tr><td>frac_slnoise_pl1 (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L419">:419</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L269">:269</a> frac_slnoise_pl1=0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L372">:372</a> frac_slnoise_pl1=(float)n_slnoise_pl1/(float)n_slhits_pl1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L447">:447</a> frac_slnoise_pl1=0;</td></tr>
<tr><td>gain_ampl_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L259">:259</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L165">:165</a> _gain_ampl_v = std::vector&lt;float&gt;(32,0.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L172">:172</a> _gain_ampl_v[i] = amplgain;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L277">:277</a> _gain_ampl_v = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td>gain_area_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTWaveform_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L258">:258</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L166">:166</a> _gain_area_v = std::vector&lt;float&gt;(32,0.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L171">:171</a> _gain_area_v[i] = areagain;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTWaveform_tool.cc#L276">:276</a> _gain_area_v = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td>gamma_dist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L361">:361</a></td>
<td></td>
<td></td></tr>
<tr><td>gamma_edep/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L359">:359</a></td>
<td></td>
<td></td></tr>
<tr><td>gamma_etot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L360">:360</a></td>
<td></td>
<td></td></tr>
<tr><td>gammadot/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L416">:416</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L339">:339</a> _gammadot = shr1-&gt;Direction().Dot(shr2-&gt;Direction());<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L641">:641</a> _gammadot = -1;</td></tr>
<tr><td>gammaemin/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L166">:166</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L253">:253</a> float _gammaemin = 1e6;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L270">:270</a> if (mcs.DetProfile().E() &lt; _gammaemin) { _gammaemin = mcs.DetProfile().E(); }</td></tr>
<tr><td>generation/i</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L826">:826</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L173">:173</a> uint _generation;    // generation, 1 is primary</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L602">:602</a> _generation = larpandora.GetGeneration(particleMap, particleMap.at(pfp-&gt;Self()));<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L666">:666</a> _generation = std::numeric_limits&lt;uint&gt;::lowest();</td></tr>
<tr><td>hit_peaktime (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L404">:404</a></td>
<td></td>
<td></td></tr>
<tr><td>hit_plane (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L407">:407</a></td>
<td></td>
<td></td></tr>
<tr><td>hit_wire (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L405">:405</a></td>
<td></td>
<td></td></tr>
<tr><td>hit_wire_cm (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L406">:406</a></td>
<td></td>
<td></td></tr>
<tr><td>hitcls1/I</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L148">:148</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L402">:402</a> _hitcls1 = Gamma2CLSMapNHit[gamma1IDX];</td></tr>
<tr><td>hitcls2/I</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L153">:153</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L424">:424</a> _hitcls2 = Gamma2CLSMapNHit[gamma2IDX];</td></tr>
<tr><td>hitpfp1/I</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L147">:147</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L121">:121</a> _hitpfp1 = _hitpfp2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L401">:401</a> _hitpfp1 = Gamma2PFPMapNHit[gamma1IDX];</td></tr>
<tr><td>hitpfp2/I</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L152">:152</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L121">:121</a> _hitpfp1 = _hitpfp2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L423">:423</a> _hitpfp2 = Gamma2PFPMapNHit[gamma2IDX];</td></tr>
<tr><td rowspan=2>hits_ratio/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1835">:1835</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L212">:212</a> float _hits_ratio;     /**&lt; Ratio between hits from showers and total number of hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1373">:1373</a> _hits_ratio = (float)_shr_hits_tot / (_trk_hits_tot + _shr_hits_tot);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1447">:1447</a> _hits_ratio = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1026</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L165">:165</a> float _hits_ratio; /**&lt; Ratio between hits from showers and total number of hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L788">:788</a> _hits_ratio = (float)_shr_hits_tot / (_trk_hits_tot + _shr_hits_tot);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L836">:836</a> _hits_ratio = 0;</td></tr>
<tr><td>hits_u/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1172">:1172</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L758">:758</a> _hits_u += nhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1371">:1371</a> _hits_u = 0;</td></tr>
<tr><td>hits_v/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1173">:1173</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L766">:766</a> _hits_v += nhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1372">:1372</a> _hits_v = 0;</td></tr>
<tr><td>hits_y/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1174">:1174</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L773">:773</a> _hits_y += nhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1373">:1373</a> _hits_y = 0;</td></tr>
<tr><td>inBeamWindow/O</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L333">:333</a></td>
<td></td>
<td></td></tr>
<tr><td>interaction/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1032">:1032</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L189">:189</a> int _interaction;      /**&lt; Interaction code from GENIE */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1245">:1245</a> _interaction = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1471">:1471</a> _interaction = neutrino.Mode();</td></tr>
<tr><td>interaction_time_abs/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoTiming_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L397">:397</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L127">:127</a> float _interaction_time_abs;    // variable stored in TTree</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L384">:384</a> _interaction_time_abs = _evtTimeNS;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L403">:403</a> _interaction_time_abs    = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>interaction_time_modulo/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutrinoTiming_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L398">:398</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L126">:126</a> float _interaction_time_modulo; // variable stored in TTree</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L383">:383</a> _interaction_time_modulo = _evtDeltaTimeNS;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutrinoTiming_tool.cc#L404">:404</a> _interaction_time_modulo = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>iou/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L183">:183</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L143">:143</a> _iou = 999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L404">:404</a> _iou = IoU(c, _clus_tmin, _clus_tmax, _plane, protonIdx2TimeSpanMap, protonIdx2PlaneMap, protonIdx2ChargeMap, cmatchidx);</td></tr>
<tr><td>isBeamFlash/O</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L335">:335</a></td>
<td></td>
<td></td></tr>
<tr><td>isBrightestInWindow/O</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L334">:334</a></td>
<td></td>
<td></td></tr>
<tr><td>isVtxInFiducial/O</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1037">:1037</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L190">:190</a> bool _isVtxInFiducial; /**&lt; true if neutrino in fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1268">:1268</a> _isVtxInFiducial = false;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1499">:1499</a> _isVtxInFiducial = searchingfornues::isFiducial(vtx,</td></tr>
<tr><td>is_hit_montecarlo_u ("std::vector<bool>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L938">:938</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1219">:1219</a> _is_hit_montecarlo_u = is_hit_montecarlo;</td></tr>
<tr><td>is_hit_montecarlo_v ("std::vector<bool>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L939">:939</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1246">:1246</a> _is_hit_montecarlo_v = is_hit_montecarlo;</td></tr>
<tr><td>is_hit_montecarlo_y ("std::vector<bool>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L940">:940</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1273">:1273</a> _is_hit_montecarlo_y = is_hit_montecarlo;</td></tr>
<tr><td>ismaxproton/I</td>
<td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L139">:139</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L91">:91</a> int _ismaxproton; // is this the highest energy proton in the event?</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L357">:357</a> _ismaxproton = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L359">:359</a> _ismaxproton = 1;</td></tr>
<tr><td>ismerged/b</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1696">:1696</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1342">:1342</a> _ismerged = searchingfornues::FindShowerTrunk(_shr_pfp_id,pfp_pxy_v,_merge_vtx,_merge_tk_ipfp, _merge_bestdot, _merge_bestdist);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1574">:1574</a> _ismerged = false;</td></tr>
<tr><td>kemax</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L170">:170</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L328">:328</a> _kemax = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L338">:338</a> if (KE &gt; _kemax) { _kemax = KE; }</td></tr>
<tr><td>kemin</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L169">:169</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L327">:327</a> _kemin = 1e6;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L337">:337</a> if (KE &lt; _kemin) { _kemin = KE; }</td></tr>
<tr><td>knobAxFFCCQEdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L518">:518</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L269">:269</a> _knobAxFFCCQEdn = evtwgt_map.find(&quot;AxFFCCQEshape_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L575">:575</a> _knobAxFFCCQEdn = 1;</td></tr>
<tr><td>knobAxFFCCQEup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L517">:517</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L268">:268</a> _knobAxFFCCQEup = evtwgt_map.find(&quot;AxFFCCQEshape_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L563">:563</a> _knobAxFFCCQEup = 1;</td></tr>
<tr><td>knobCCMECdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L516">:516</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L265">:265</a> _knobCCMECdn = evtwgt_map.find(&quot;XSecShape_CCMEC_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L574">:574</a> _knobCCMECdn = 1;</td></tr>
<tr><td>knobCCMECup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L515">:515</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L264">:264</a> _knobCCMECup = evtwgt_map.find(&quot;XSecShape_CCMEC_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L562">:562</a> _knobCCMECup = 1;</td></tr>
<tr><td>knobDecayAngMECdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L522">:522</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L277">:277</a> _knobDecayAngMECdn = evtwgt_map.find(&quot;DecayAngMEC_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L577">:577</a> _knobDecayAngMECdn = 1;</td></tr>
<tr><td>knobDecayAngMECup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L521">:521</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L276">:276</a> _knobDecayAngMECup = evtwgt_map.find(&quot;DecayAngMEC_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L565">:565</a> _knobDecayAngMECup = 1;</td></tr>
<tr><td>knobNormCCCOHdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L530">:530</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L293">:293</a> _knobNormCCCOHdn = evtwgt_map.find(&quot;NormCCCOH_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L581">:581</a> _knobNormCCCOHdn = 1;</td></tr>
<tr><td>knobNormCCCOHup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L529">:529</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L292">:292</a> _knobNormCCCOHup = evtwgt_map.find(&quot;NormCCCOH_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L569">:569</a> _knobNormCCCOHup = 1;</td></tr>
<tr><td>knobNormNCCOHdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L532">:532</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L297">:297</a> _knobNormNCCOHdn = evtwgt_map.find(&quot;NormNCCOH_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L582">:582</a> _knobNormNCCOHdn = 1;</td></tr>
<tr><td>knobNormNCCOHup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L531">:531</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L296">:296</a> _knobNormNCCOHup = evtwgt_map.find(&quot;NormNCCOH_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L570">:570</a> _knobNormNCCOHup = 1;</td></tr>
<tr><td>knobRPA_CCQE_Reduceddn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L528">:528</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L289">:289</a> //  _knobRPA_CCQE_Reduceddn = evtwgt_map.find(&quot;RPA_CCQE_Reduced_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L580">:580</a> //_knobRPA_CCQE_Reduceddn = 1;</td></tr>
<tr><td>knobRPA_CCQE_Reducedup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L527">:527</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L288">:288</a> //  _knobRPA_CCQE_Reducedup = evtwgt_map.find(&quot;RPA_CCQE_Reduced_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L568">:568</a> //_knobRPA_CCQE_Reducedup = 1;</td></tr>
<tr><td>knobRPAdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L514">:514</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L261">:261</a> _knobRPAdn = evtwgt_map.find(&quot;RPA_CCQE_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L573">:573</a> _knobRPAdn = 1;</td></tr>
<tr><td>knobRPAup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L513">:513</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L260">:260</a> _knobRPAup = evtwgt_map.find(&quot;RPA_CCQE_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L561">:561</a> _knobRPAup = 1;</td></tr>
<tr><td>knobThetaDelta2NRaddn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L526">:526</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L285">:285</a> _knobThetaDelta2NRaddn = evtwgt_map.find(&quot;ThetaDelta2NRad_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L579">:579</a> _knobThetaDelta2NRaddn = 1;</td></tr>
<tr><td>knobThetaDelta2NRadup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L525">:525</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L284">:284</a> _knobThetaDelta2NRadup = evtwgt_map.find(&quot;ThetaDelta2NRad_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L567">:567</a> _knobThetaDelta2NRadup = 1;</td></tr>
<tr><td>knobThetaDelta2Npidn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L524">:524</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L281">:281</a> _knobThetaDelta2Npidn = evtwgt_map.find(&quot;Theta_Delta2Npi_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L578">:578</a> _knobThetaDelta2Npidn = 1;</td></tr>
<tr><td>knobThetaDelta2Npiup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L523">:523</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L280">:280</a> _knobThetaDelta2Npiup = evtwgt_map.find(&quot;Theta_Delta2Npi_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L566">:566</a> _knobThetaDelta2Npiup = 1;</td></tr>
<tr><td>knobVecFFCCQEdn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L520">:520</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L273">:273</a> _knobVecFFCCQEdn = evtwgt_map.find(&quot;VecFFCCQEshape_UBGenie&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L576">:576</a> _knobVecFFCCQEdn = 1;</td></tr>
<tr><td>knobVecFFCCQEup/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L519">:519</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L272">:272</a> _knobVecFFCCQEup = evtwgt_map.find(&quot;VecFFCCQEshape_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L564">:564</a> _knobVecFFCCQEup = 1;</td></tr>
<tr><td>knobxsr_scc_Fa3dn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L536">:536</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L305">:305</a> _knobxsr_scc_Fa3dn = evtwgt_map.find(&quot;xsr_scc_Fa3_SCC&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L584">:584</a> _knobxsr_scc_Fa3dn = 1;</td></tr>
<tr><td>knobxsr_scc_Fa3up/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L535">:535</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L304">:304</a> _knobxsr_scc_Fa3up = evtwgt_map.find(&quot;xsr_scc_Fa3_SCC&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L572">:572</a> _knobxsr_scc_Fa3up = 1;</td></tr>
<tr><td>knobxsr_scc_Fv3dn/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L534">:534</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L301">:301</a> _knobxsr_scc_Fv3dn = evtwgt_map.find(&quot;xsr_scc_Fv3_SCC&quot;)-&gt;second[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L583">:583</a> _knobxsr_scc_Fv3dn = 1;</td></tr>
<tr><td>knobxsr_scc_Fv3up/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L533">:533</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L300">:300</a> _knobxsr_scc_Fv3up = evtwgt_map.find(&quot;xsr_scc_Fv3_SCC&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L571">:571</a> _knobxsr_scc_Fv3up = 1;</td></tr>
<tr><td>leeweight/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L996">:996</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L540">:540</a> _leeweight = it-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1210">:1210</a> _leeweight = 0;</td></tr>
<tr><td>lep_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1137">:1137</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L250">:250</a> float _lep_e; // lepton energy (if one exists) [GeV]</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1212">:1212</a> _lep_e = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1475">:1475</a> _lep_e = neutrino.Lepton().E();</td></tr>
<tr><td>longest/I</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L845">:845</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L243">:243</a> int _longest; // longest track in slice?</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L619">:619</a> _longest = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L621">:621</a> _longest = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L730">:730</a> _longest = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>mass_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L419">:419</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L342">:342</a> _mass_U = sqrt( 2 * _energy1_U * _energy2_U * (1 - _gammadot ) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L644">:644</a> _mass_U = -1;</td></tr>
<tr><td>mass_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L418">:418</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L341">:341</a> _mass_V = sqrt( 2 * _energy1_V * _energy2_V * (1 - _gammadot ) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L643">:643</a> _mass_V = -1;</td></tr>
<tr><td>mass_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L417">:417</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L340">:340</a> _mass_Y = sqrt( 2 * _energy1_Y * _energy2_Y * (1 - _gammadot ) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L642">:642</a> _mass_Y = -1;</td></tr>
<tr><td rowspan=2>matched_E/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1833">:1833</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L246">:246</a> float _matched_E; /**&lt; Total kinetic energy of the MCParticles matched to PFParticles */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L723">:723</a> _matched_E += ke;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1188">:1188</a> _matched_E += ke;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1616">:1616</a> _matched_E = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1024</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L197">:197</a> float _matched_E; /**&lt; Total kinetic energy of the MCParticles matched to PFParticles */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L508">:508</a> _matched_E += ke;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L738">:738</a> _matched_E += ke;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L912">:912</a> _matched_E = 0;</td></tr>
<tr><td>maxtrklen/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L352">:352</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L85">:85</a> float _maxtrklen;                                        // maximum track length for any track associated in the slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L196">:196</a> _maxtrklen = pfp_pxy.get&lt;recob::Track&gt;()[0]-&gt;Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L394">:394</a> _maxtrklen = 0;</td></tr>
<tr><td>mc_E ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1181">:1181</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_completeness ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1200">:1200</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L822">:822</a> _mc_completeness[i] = completeness;</td></tr>
<tr><td>mc_end_p ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1198">:1198</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L296">:296</a> std::vector&lt;float&gt; _mc_end_p; // final particle momentum</td>
<td></td></tr>
<tr><td>mc_endx ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1190">:1190</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_endy ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1191">:1191</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_endz ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1192">:1192</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_n_elastic ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1183">:1183</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L290">:290</a> std::vector&lt;uint&gt; _mc_n_elastic; // number of elastic scatters</td>
<td></td></tr>
<tr><td>mc_n_inelastic ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1184">:1184</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L291">:291</a> std::vector&lt;uint&gt; _mc_n_inelastic; // number of inelastic scatters</td>
<td></td></tr>
<tr><td>mc_pdg ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1180">:1180</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_purity ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1201">:1201</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L823">:823</a> _mc_purity[i] = purity;</td></tr>
<tr><td>mc_px ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1194">:1194</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_py ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1195">:1195</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_pz ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1196">:1196</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_vx ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1186">:1186</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_vy ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1187">:1187</a></td>
<td></td>
<td></td></tr>
<tr><td>mc_vz ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1188">:1188</a></td>
<td></td>
<td></td></tr>
<tr><td>mcf_actvol/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L208">:208</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L79">:79</a> int _mcf_actvol; // is neutrino interaction in active volume</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L142">:142</a> _mcf_actvol = tpcActiveBox.ContainsPosition(geo::Point_t(nu.Vx(),nu.Vy(),nu.Vz()));<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L229">:229</a> _mcf_actvol = -1;</td></tr>
<tr><td>mcf_lep_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L207">:207</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L78">:78</a> float _mcf_lep_e; // lepton energy</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L138">:138</a> _mcf_lep_e = neutrino.Lepton().E();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L185">:185</a> (((_mcf_lep_e-0.105)&gt;0.02 &amp;&amp; _mcf_lep_e&lt;0.3) || _mcf_mcshr_elec_etot&gt;15)) _mcf_pass_ccnopi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L194">:194</a> (((_mcf_lep_e-0.105)&gt;0.02 &amp;&amp; _mcf_lep_e&lt;0.4) || _mcf_mcshr_elec_etot&gt;35)) _mcf_pass_cccpi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L228">:228</a> _mcf_lep_e = -1;</td></tr>
<tr><td>mcf_mcshr_elec_etot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L216">:216</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L87">:87</a> float _mcf_mcshr_elec_etot; // electron MCShower max energy</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L169">:169</a> _mcf_mcshr_elec_etot = mcs.Start().E();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L185">:185</a> (((_mcf_lep_e-0.105)&gt;0.02 &amp;&amp; _mcf_lep_e&lt;0.3) || _mcf_mcshr_elec_etot&gt;15)) _mcf_pass_ccnopi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L194">:194</a> (((_mcf_lep_e-0.105)&gt;0.02 &amp;&amp; _mcf_lep_e&lt;0.4) || _mcf_mcshr_elec_etot&gt;35)) _mcf_pass_cccpi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L237">:237</a> _mcf_mcshr_elec_etot = -1.;</td></tr>
<tr><td>mcf_nem/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L211">:211</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L82">:82</a> int _mcf_nem; // number of e-</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L155">:155</a> if (part.PdgCode() == 11) _mcf_nem += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L232">:232</a> _mcf_nem = 0;</td></tr>
<tr><td>mcf_nep/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L212">:212</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L83">:83</a> int _mcf_nep; // number of e+</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L156">:156</a> if (part.PdgCode() == -11) _mcf_nep += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L233">:233</a> _mcf_nep = 0;</td></tr>
<tr><td>mcf_nmm/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L209">:209</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L80">:80</a> int _mcf_nmm; // number of mu-</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L152">:152</a> if (part.PdgCode() == 13) _mcf_nmm += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L230">:230</a> _mcf_nmm = 0;</td></tr>
<tr><td>mcf_nmp/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L210">:210</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L81">:81</a> int _mcf_nmp; // number of mu+</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L153">:153</a> if (part.PdgCode() == -13) _mcf_nmp += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L231">:231</a> _mcf_nmp = 0;</td></tr>
<tr><td>mcf_np0/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L213">:213</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L84">:84</a> int _mcf_np0; // number of pi0</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L158">:158</a> if (part.PdgCode() == 111) _mcf_np0 += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L234">:234</a> _mcf_np0 = 0;</td></tr>
<tr><td>mcf_npm/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L215">:215</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L86">:86</a> int _mcf_npm; // number of pi-</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L161">:161</a> if (part.PdgCode() == -211) _mcf_npm += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L236">:236</a> _mcf_npm = 0;</td></tr>
<tr><td>mcf_npp/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L214">:214</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L85">:85</a> int _mcf_npp; // number of pi+</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L160">:160</a> if (part.PdgCode() == 211) _mcf_npp += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L235">:235</a> _mcf_npp = 0;</td></tr>
<tr><td>mcf_nu_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L206">:206</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L77">:77</a> float _mcf_nu_e; // neutrino energy</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L137">:137</a> _mcf_nu_e = nu.Trajectory().E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L189">:189</a> _mcf_np0==0 &amp;&amp; _mcf_npp==0 &amp;&amp; _mcf_npm==0 &amp;&amp; _mcf_nu_e&gt;0.9) _mcf_pass_ncnopi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L227">:227</a> _mcf_nu_e = -1.;</td></tr>
<tr><td>mcf_pass_cccpi/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L221">:221</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L93">:93</a> int _mcf_pass_cccpi; // pass cccpi filter</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L191">:191</a> _mcf_pass_cccpi = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L194">:194</a> (((_mcf_lep_e-0.105)&gt;0.02 &amp;&amp; _mcf_lep_e&lt;0.4) || _mcf_mcshr_elec_etot&gt;35)) _mcf_pass_cccpi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L242">:242</a> _mcf_pass_cccpi = -1;</td></tr>
<tr><td>mcf_pass_ccnopi/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L219">:219</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L91">:91</a> int _mcf_pass_ccnopi; // pass ccnopi filter</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L182">:182</a> _mcf_pass_ccnopi = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L185">:185</a> (((_mcf_lep_e-0.105)&gt;0.02 &amp;&amp; _mcf_lep_e&lt;0.3) || _mcf_mcshr_elec_etot&gt;15)) _mcf_pass_ccnopi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L240">:240</a> _mcf_pass_ccnopi = -1;</td></tr>
<tr><td>mcf_pass_ccpi0/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L217">:217</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L89">:89</a> int _mcf_pass_ccpi0; // pass ccpi0 filter</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L176">:176</a> _mcf_pass_ccpi0 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L177">:177</a> if (_mcf_actvol==1 &amp;&amp; _mcf_nmm==1 &amp;&amp; _mcf_nem==0 &amp;&amp; _mcf_nep==0 &amp;&amp; _mcf_np0==1) _mcf_pass_ccpi0 = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L238">:238</a> _mcf_pass_ccpi0 = -1;</td></tr>
<tr><td>mcf_pass_nccpi/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L222">:222</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L94">:94</a> int _mcf_pass_nccpi; // pass nccpi filter</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L196">:196</a> _mcf_pass_nccpi = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L198">:198</a> _mcf_np0==0 &amp;&amp; (_mcf_npp==1 || _mcf_npm==1)) _mcf_pass_nccpi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L243">:243</a> _mcf_pass_nccpi = -1;</td></tr>
<tr><td>mcf_pass_ncnopi/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L220">:220</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L92">:92</a> int _mcf_pass_ncnopi; // pass ncnopi filter</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L187">:187</a> _mcf_pass_ncnopi = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L189">:189</a> _mcf_np0==0 &amp;&amp; _mcf_npp==0 &amp;&amp; _mcf_npm==0 &amp;&amp; _mcf_nu_e&gt;0.9) _mcf_pass_ncnopi = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L241">:241</a> _mcf_pass_ncnopi = -1;</td></tr>
<tr><td>mcf_pass_ncpi0/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCFilter_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L218">:218</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L90">:90</a> int _mcf_pass_ncpi0; // pass ncpi0 filter</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L179">:179</a> _mcf_pass_ncpi0 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L180">:180</a> if (_mcf_actvol==1 &amp;&amp; _mcf_nmm==0 &amp;&amp; _mcf_nmp==0 &amp;&amp; _mcf_nem==0 &amp;&amp; _mcf_nep==0 &amp;&amp; _mcf_np0==1) _mcf_pass_ncpi0 = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCFilter_tool.cc#L239">:239</a> _mcf_pass_ncpi0 = -1;</td></tr>
<tr><td>mcgamma0_e/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L375">:375</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L521">:521</a> _mcgamma0_e = mcp.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L607">:607</a> _mcgamma0_e = 0;</td></tr>
<tr><td>mcgamma0_px/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L376">:376</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L523">:523</a> _mcgamma0_px = _mcgamma0_mom.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L608">:608</a> _mcgamma0_px = 0;</td></tr>
<tr><td>mcgamma0_py/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L377">:377</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L524">:524</a> _mcgamma0_py = _mcgamma0_mom.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L609">:609</a> _mcgamma0_py = 0;</td></tr>
<tr><td>mcgamma0_pz/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L378">:378</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L525">:525</a> _mcgamma0_pz = _mcgamma0_mom.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L610">:610</a> _mcgamma0_pz = 0;</td></tr>
<tr><td>mcgamma1_e/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L381">:381</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L529">:529</a> _mcgamma1_e = mcp.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L611">:611</a> _mcgamma1_e = 0;</td></tr>
<tr><td>mcgamma1_px/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L382">:382</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L531">:531</a> _mcgamma1_px = _mcgamma1_mom.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L612">:612</a> _mcgamma1_px = 0;</td></tr>
<tr><td>mcgamma1_py/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L383">:383</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L532">:532</a> _mcgamma1_py = _mcgamma1_mom.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L613">:613</a> _mcgamma1_py = 0;</td></tr>
<tr><td>mcgamma1_pz/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L384">:384</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L533">:533</a> _mcgamma1_pz = _mcgamma1_mom.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L614">:614</a> _mcgamma1_pz = 0;</td></tr>
<tr><td>mcrcdot0/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L379">:379</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L91">:91</a> float _mcrcdot0, _mcrcdot1; // dot product between MC gamma and RC gamma. Each MC gamma matched to best RC gamma</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L259">:259</a> _mcrcdot0 = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L347">:347</a> _mcrcdot0 = dot1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L359">:359</a> _mcrcdot0 = dot2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L617">:617</a> _mcrcdot0 = -1;</td></tr>
<tr><td>mcrcdot1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L385">:385</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L91">:91</a> float _mcrcdot0, _mcrcdot1; // dot product between MC gamma and RC gamma. Each MC gamma matched to best RC gamma</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L264">:264</a> _mcrcdot1 = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L352">:352</a> _mcrcdot1 = dot1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L364">:364</a> _mcrcdot1 = dot2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L618">:618</a> _mcrcdot1 = -1;</td></tr>
<tr><td>mcrce0/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L380">:380</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L92">:92</a> float _mcrce0, _mcrce1; // energy of reconstructed photon associated to the MC one</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L260">:260</a> _mcrce0   = shr-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L348">:348</a> _mcrce0   = shr1-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L360">:360</a> _mcrce0   = shr2-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L615">:615</a> _mcrce0 = 0;</td></tr>
<tr><td>mcrce1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L386">:386</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L92">:92</a> float _mcrce0, _mcrce1; // energy of reconstructed photon associated to the MC one</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L265">:265</a> _mcrce1   = shr-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L353">:353</a> _mcrce1   = shr1-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L365">:365</a> _mcrce1   = shr2-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L616">:616</a> _mcrce1 = 0;</td></tr>
<tr><td>mcshr_edep/F</td>
<td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L90">:90</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L127">:127</a> _mcshr_edep = 0.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L131">:131</a> _mcshr_edep = mcs_h-&gt;at(s).DetProfile().E();</td></tr>
<tr><td>merge_bestdist/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1698">:1698</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1576">:1576</a> _merge_bestdist = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>merge_bestdot/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1697">:1697</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1575">:1575</a> _merge_bestdot = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>merge_tk_ipfp/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1702">:1702</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1580">:1580</a> _merge_tk_ipfp = 0;</td></tr>
<tr><td>merge_vtx_x/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1699">:1699</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1343">:1343</a> _merge_vtx_x = _merge_vtx.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1577">:1577</a> _merge_vtx_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>merge_vtx_y/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1700">:1700</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1344">:1344</a> _merge_vtx_y = _merge_vtx.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1578">:1578</a> _merge_vtx_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>merge_vtx_z/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1701">:1701</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1345">:1345</a> _merge_vtx_z = _merge_vtx.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1579">:1579</a> _merge_vtx_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>mucs/I</td>
<td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L121">:121</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L236">:236</a> if (_mucs) { // check that it is through-oging)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L231">:231</a> _mucs = ctag_ptr_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L244">:244</a> if (fOnlyTagged &amp;&amp; (_mucs != 1) ) continue;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L245">:245</a> //if (!fOnlyTagged &amp;&amp; (_mucs != 0) ) continue;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L285">:285</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_mucs = _mucs; }</td></tr>
<tr><td>mucs_score/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L137">:137</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L179">:179</a> _mucs_score = -1; // this way we know if a MuCS track was tagged in the event</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L179">:179</a> _mucs_score = -1; // this way we know if a MuCS track was tagged in the event<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L291">:291</a> _mucs_score = _score;</td></tr>
<tr><td>muon_c/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1063">:1063</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L195">:195</a> float _muon_e, _muon_p, _muon_c;    /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L852">:852</a> _muon_c = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1278">:1278</a> _muon_c = 0;</td></tr>
<tr><td>muon_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1062">:1062</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L195">:195</a> float _muon_e, _muon_p, _muon_c;    /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1276">:1276</a> _muon_e = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1546">:1546</a> _muon_e = part.Momentum(0).E();</td></tr>
<tr><td>muon_p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1064">:1064</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L195">:195</a> float _muon_e, _muon_p, _muon_c;    /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L851">:851</a> _muon_p = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1277">:1277</a> _muon_p = 0;</td></tr>
<tr><td>n_mcs/I</td>
<td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L89">:89</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L126">:126</a> _n_mcs = mcs_h-&gt;size();</td></tr>
<tr><td>n_nonprim_pfps/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L691">:691</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L126">:126</a> unsigned int _n_nonprim_pfps;		// Number of non-prime pfps in event</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L370">:370</a> _n_nonprim_pfps = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L610">:610</a> _n_nonprim_pfps = pfp_counter;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L760">:760</a> _n_nonprim_pfps = 0;</td></tr>
<tr><td>n_pfps/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1146">:1146</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L602">:602</a> _n_pfps = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1313">:1313</a> _n_pfps = 0;</td></tr>
<tr><td>n_showers/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1148">:1148</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1315">:1315</a> _n_showers = 0;</td></tr>
<tr><td rowspan=2>n_showers_contained/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1831">:1831</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L134">:134</a> unsigned int _n_showers_contained; /**&lt; Number of showers with a starting point within the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1435">:1435</a> _n_showers_contained = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1022</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L109">:109</a> unsigned int _n_showers_contained; /**&lt; Number of showers with a starting point within the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L827">:827</a> _n_showers_contained = 0;</td></tr>
<tr><td>n_showers_contained_MCStool/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L738">:738</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L839">:839</a> _shr_pfp_id = 0; _shr_hits_max = 0; _n_showers_contained = 0;  _hits_outfv = 0;</td></tr>
<tr><td>n_shrSpcPts/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L767">:767</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L207">:207</a> int _n_shrSpcPts; /**&lt; Number of spacepoints of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L490">:490</a> _n_shrSpcPts = PFPcloud.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L852">:852</a> _shrPCALen = -1; _n_shrSpcPts = -1;</td></tr>
<tr><td>n_tracks/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1147">:1147</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1314">:1314</a> _n_tracks = 0;</td></tr>
<tr><td rowspan=2>n_tracks_contained/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1830">:1830</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L135">:135</a> unsigned int _n_tracks_contained;  /**&lt; Number of tracks fully contained in the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1436">:1436</a> _n_tracks_contained = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1021</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L110">:110</a> unsigned int _n_tracks_contained; /**&lt; Number of tracks fully contained in the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L828">:828</a> _n_tracks_contained = 0;</td></tr>
<tr><td>n_tracks_pandora/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L183">:183</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L154">:154</a> _n_tracks_pandora = pandora_tracks.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L198">:198</a> _n_tracks_pandora = -1;</td></tr>
<tr><td>n_tracks_tkfit/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L189">:189</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L155">:155</a> _n_tracks_tkfit = fitted_tracks.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L204">:204</a> _n_tracks_tkfit = -1;</td></tr>
<tr><td>nclose/I</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L171">:171</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L142">:142</a> _nclose = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L389">:389</a> _nclose = IsProtonIsolated(clus_hit_v,hit_h);</td></tr>
<tr><td rowspan=3>nelec/I</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L165">:165</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L772">:772</a> _nelec   = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L781">:781</a> _nelec += 1;</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1066</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L196">:196</a> int _nelec;                         /**&lt; is there a final-state electron from the neutrino? [1=yes 0=no] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L196">:196</a> int _nelec;                         /**&lt; is there a final-state electron from the neutrino? [1=yes 0=no] */<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1280">:1280</a> _nelec = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1503">:1503</a> _nelec = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1554">:1554</a> _nelec += 1;</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:83</td>
<td></td>
<td></td></tr>
<tr><td>neta/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1097">:1097</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L210">:210</a> int _neta;                         /**&lt; is there a final-state eta from the neutrino? [1=yes 0=no] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L210">:210</a> int _neta;                         /**&lt; is there a final-state eta from the neutrino? [1=yes 0=no] */<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1300">:1300</a> _neta = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1523">:1523</a> _neta += 1;</td></tr>
<tr><td>neutrino_score/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L293">:293</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L242">:242</a> _neutrino_score = _score;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L311">:311</a> _neutrino_score           = 1e6;</td></tr>
<tr><td>nflag_pl1 (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L414">:414</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L376">:376</a> nflag_pl1=n_flag_pl1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L448">:448</a> nflag_pl1=0;</td></tr>
<tr><td>ngamma/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L391">:391</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L636">:636</a> _ngamma = 0;</td></tr>
<tr><td rowspan=2>nhit/I</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L166">:166</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L132">:132</a> _nhit = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L398">:398</a> _nhit  = gaushit_hit_v.size();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:146</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L185">:185</a> _nhit = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L382">:382</a> _nhit  = gaushit_hit_v.size();</td></tr>
<tr><td>nhits_pl1 (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L418">:418</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L380">:380</a> nhits_pl1=n_hits_pl1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L452">:452</a> nhits_pl1=0;</td></tr>
<tr><td>nmuon/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1061">:1061</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L194">:194</a> int _nmuon;                         /**&lt; is there a final-state muon from the neutrino? [1=yes 0=no] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L194">:194</a> int _nmuon;                         /**&lt; is there a final-state muon from the neutrino? [1=yes 0=no] */<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1275">:1275</a> _nmuon = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1504">:1504</a> _nmuon = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1542">:1542</a> _nmuon += 1;</td></tr>
<tr><td>nneutron/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1082">:1082</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L203">:203</a> int _nneutron;                /**&lt; how many neutrons are there? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1303">:1303</a> _nneutron = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1508">:1508</a> _nneutron = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1589">:1589</a> _nneutron += 1;</td></tr>
<tr><td>nnoise_pl1 (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L415">:415</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L377">:377</a> nnoise_pl1=n_noise_pl1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L449">:449</a> nnoise_pl1=0;</td></tr>
<tr><td>nonprim_backtracked_completeness ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L669">:669</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L99">:99</a> std::vector&lt;float&gt; _nonprim_backtracked_completeness;   // completeness of backtracking</td>
<td></td></tr>
<tr><td>nonprim_backtracked_e ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L666">:666</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L96">:96</a> std::vector&lt;float&gt; _nonprim_backtracked_e;              // energy of nonprim_backtracked particle</td>
<td></td></tr>
<tr><td>nonprim_backtracked_overlay_purity ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L670">:670</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L100">:100</a> std::vector&lt;float&gt; _nonprim_backtracked_overlay_purity; // purity of overlay</td>
<td></td></tr>
<tr><td>nonprim_backtracked_pdg ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L665">:665</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L95">:95</a> std::vector&lt;int&gt;   _nonprim_backtracked_pdg;            // PDG code of nonprim_backtracked particle</td>
<td></td></tr>
<tr><td>nonprim_backtracked_process ("std::vector<std::__cxx11::string>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L689">:689</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_purity ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L668">:668</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L98">:98</a> std::vector&lt;float&gt; _nonprim_backtracked_purity;         // purity of backtracking</td>
<td></td></tr>
<tr><td>nonprim_backtracked_px ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L672">:672</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_py ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L673">:673</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_pz ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L674">:674</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_sce_start_U ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L686">:686</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_sce_start_V ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L687">:687</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_sce_start_Y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L688">:688</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_sce_start_x ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L683">:683</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_sce_start_y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L684">:684</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_sce_start_z ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L685">:685</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_U ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L680">:680</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_V ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L681">:681</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_Y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L682">:682</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_t ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L679">:679</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_x ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L676">:676</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L677">:677</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_start_z ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L678">:678</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_backtracked_tid ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L667">:667</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L97">:97</a> std::vector&lt;int&gt;   _nonprim_backtracked_tid;            // track-id of nonprim_backtracked particle</td>
<td></td></tr>
<tr><td>nonprim_pfp_generation_v ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L694">:694</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L122">:122</a> //std::vector&lt;uint&gt; _nonprim_generation;    // generation, 1 is primary</td>
<td></td></tr>
<tr><td>nonprim_pfpdg ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L693">:693</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L121">:121</a> std::vector&lt;int&gt; nonprim_pfpdg;          // PDG code of non primary pfp</td>
<td></td></tr>
<tr><td>nonprim_slc_id_v ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L696">:696</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_topo_score_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L695">:695</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_calo_energy_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L726">:726</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L558">:558</a> _nonprim_trk_calo_energy_u_v.back() = calo_energy;</td></tr>
<tr><td>nonprim_trk_calo_energy_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L727">:727</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L564">:564</a> _nonprim_trk_calo_energy_v_v.back() = calo_energy;</td></tr>
<tr><td>nonprim_trk_calo_energy_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L728">:728</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L570">:570</a> _nonprim_trk_calo_energy_y_v.back() = calo_energy;</td></tr>
<tr><td>nonprim_trk_distance_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L742">:742</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_end_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L746">:746</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_end_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L747">:747</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_end_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L748">:748</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_len_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L754">:754</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_llr_pid_score_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L724">:724</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L575">:575</a> _nonprim_trk_llr_pid_score_v.back() = atan(_nonprim_trk_llr_pid_v.back() / 100.) * 2 / 3.14159266;</td></tr>
<tr><td>nonprim_trk_llr_pid_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L720">:720</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L557">:557</a> _nonprim_trk_llr_pid_u_v.back() = llr_pid;</td></tr>
<tr><td>nonprim_trk_llr_pid_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L723">:723</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L573">:573</a> _nonprim_trk_llr_pid_v.back() += llr_pid;</td></tr>
<tr><td>nonprim_trk_llr_pid_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L721">:721</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L563">:563</a> _nonprim_trk_llr_pid_v_v.back() = llr_pid;</td></tr>
<tr><td>nonprim_trk_llr_pid_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L722">:722</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L569">:569</a> _nonprim_trk_llr_pid_y_v.back() = llr_pid;</td></tr>
<tr><td>nonprim_trk_nhits_u_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L730">:730</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L559">:559</a> _nonprim_trk_nhits_u_v.back() = trk_nhits;</td></tr>
<tr><td>nonprim_trk_nhits_v_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L731">:731</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L565">:565</a> _nonprim_trk_nhits_v_v.back() = trk_nhits;</td></tr>
<tr><td>nonprim_trk_nhits_y_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L732">:732</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L571">:571</a> _nonprim_trk_nhits_y_v.back() = trk_nhits;</td></tr>
<tr><td>nonprim_trk_phi_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L744">:744</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_sce_end_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L750">:750</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_sce_end_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L751">:751</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_sce_end_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L752">:752</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_sce_start_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L738">:738</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_sce_start_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L739">:739</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_sce_start_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L740">:740</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_score_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L718">:718</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_start_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L734">:734</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_start_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L735">:735</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_start_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L736">:736</a></td>
<td></td>
<td></td></tr>
<tr><td>nonprim_trk_theta_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/NeutronAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/NeutronAnalysis_tool.cc#L743">:743</a></td>
<td></td>
<td></td></tr>
<tr><td>npi0/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1077">:1077</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L200">:200</a> int _npi0;                          /**&lt; how many pi0s are there? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1290">:1290</a> _npi0 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1505">:1505</a> _npi0 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1565">:1565</a> _npi0 += 1;</td></tr>
<tr><td>npion/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1091">:1091</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L207">:207</a> int _npion;                            /**&lt; how many pions are there? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1295">:1295</a> _npion = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1507">:1507</a> _npion = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1597">:1597</a> _npion += 1;</td></tr>
<tr><td>nplanehits_U/I</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L831">:831</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L671">:671</a> _nplanehits_U = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L985">:985</a> _nplanehits_U = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L991">:991</a> _nplanehits_U = nhits;</td></tr>
<tr><td>nplanehits_V/I</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L832">:832</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L672">:672</a> _nplanehits_V = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L986">:986</a> _nplanehits_V = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L995">:995</a> _nplanehits_V = nhits;</td></tr>
<tr><td>nplanehits_Y/I</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L833">:833</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L673">:673</a> _nplanehits_Y = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L987">:987</a> _nplanehits_Y = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L999">:999</a> _nplanehits_Y = nhits;</td></tr>
<tr><td>nproton/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1085">:1085</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L204">:204</a> int _nproton;                 /**&lt; how many protons are there? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1305">:1305</a> _nproton = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1506">:1506</a> _nproton = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1579">:1579</a> _nproton += 1;</td></tr>
<tr><td>nreco/I</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L171">:171</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L195">:195</a> _nreco = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L253">:253</a> _nreco = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L347">:347</a> _nreco += 1;</td></tr>
<tr><td rowspan=2>nshower/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L389">:389</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L429">:429</a> _nshower = std::numeric_limits&lt;int&gt;::min();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L638">:638</a> _nshower = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:350</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L206">:206</a> _nshower += nshr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L396">:396</a> _nshower = 0;</td></tr>
<tr><td rowspan=2>nshr/I</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L167">:167</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L133">:133</a> _nshr = 0;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:147</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L186">:186</a> _nshr = 0;</td></tr>
<tr><td>nslhits_pl1 (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L416">:416</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L378">:378</a> nslhits_pl1=n_slhits_pl1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L450">:450</a> nslhits_pl1=0;</td></tr>
<tr><td>nslice/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1100">:1100</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L216">:216</a> int _nslice;     /**&lt; number of slice in the event */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L913">:913</a> _nslice += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1271">:1271</a> _nslice = 0;</td></tr>
<tr><td>nslnoise_pl1 (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L417">:417</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L379">:379</a> nslnoise_pl1=n_slnoise_pl1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L451">:451</a> nslnoise_pl1=0;</td></tr>
<tr><td rowspan=2>ntrack/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L390">:390</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L430">:430</a> _ntrack  = std::numeric_limits&lt;int&gt;::min();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L637">:637</a> _ntrack = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:351</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L190">:190</a> _ntrack += ntrk;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L397">:397</a> _ntrack = 0;</td></tr>
<tr><td>ntrk/I</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L168">:168</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L134">:134</a> _ntrk = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L289">:289</a> _ntrk = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L300">:300</a> _ntrk += 1;</td></tr>
<tr><td>nu_centerX/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L387">:387</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L213">:213</a> _nu_centerX = slice.m_centerX;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L407">:407</a> _nu_centerX = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>nu_centerY/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L388">:388</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L214">:214</a> _nu_centerY = slice.m_centerY;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L408">:408</a> _nu_centerY = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>nu_centerZ/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L389">:389</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L215">:215</a> _nu_centerZ = slice.m_centerZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L409">:409</a> _nu_centerZ = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>nu_completeness_from_pfp/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L413">:413</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L317">:317</a> nu_completeness_from_pfp = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L374">:374</a> nu_completeness_from_pfp += npfnuhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L377">:377</a> nu_completeness_from_pfp /= origevnunhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L421">:421</a> nu_completeness_from_pfp = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>nu_decay_mode/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1014">:1014</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L181">:181</a> int _nu_decay_mode;    /**&lt; decay mode that lead to this neutrino in beam simulation [http://www.hep.utexas.edu/~zarko/wwwgnumi/v19/] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1230">:1230</a> _nu_decay_mode = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1441">:1441</a> _nu_decay_mode = flux.fndecay;</td></tr>
<tr><td rowspan=3>nu_e/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L160">:160</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L766">:766</a> _nu_e  = nu.Trajectory().E(0);</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1033</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L172">:172</a> float _nu_e;  /**&lt; neutrino energy [GeV] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1211">:1211</a> _nu_e = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1473">:1473</a> _nu_e = nu.Trajectory().E(0);</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:78</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L117">:117</a> _nu_e   = nu.Trajectory().E(0);</td></tr>
<tr><td>nu_flashmatch_score/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L386">:386</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L190">:190</a> _nu_flashmatch_score = fmscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L406">:406</a> _nu_flashmatch_score = 1e6;</td></tr>
<tr><td>nu_hadron_pdg/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1013">:1013</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L180">:180</a> int _nu_hadron_pdg;    /**&lt; PDG code of hadron eventually producing neutrino [http://www.hep.utexas.edu/~zarko/wwwgnumi/v19/] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1229">:1229</a> _nu_hadron_pdg = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1440">:1440</a> _nu_hadron_pdg = flux.ftptype;</td></tr>
<tr><td>nu_l/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1034">:1034</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L173">:173</a> float _nu_l;  /**&lt; propagation length [m] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1213">:1213</a> _nu_l = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1460">:1460</a> _nu_l = flux.fdk2gen + flux.fgen2vtx;</td></tr>
<tr><td>nu_parent_pdg/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1012">:1012</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L179">:179</a> int _nu_parent_pdg;    /**&lt; neutrino parent&#x27;s PDG code [http://www.hep.utexas.edu/~zarko/wwwgnumi/v19/] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1228">:1228</a> _nu_parent_pdg = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1439">:1439</a> _nu_parent_pdg = flux.fptype;</td></tr>
<tr><td>nu_pdg/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1010">:1010</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L177">:177</a> int _nu_pdg;           /**&lt; neutrino PDG code */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1226">:1226</a> _nu_pdg = std::numeric_limits&lt;int&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1472">:1472</a> _nu_pdg = nu.PdgCode();</td></tr>
<tr><td>nu_pt/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1035">:1035</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L174">:174</a> float _nu_pt; /**&lt; transverse momentum of interaction [GeV/c] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1215">:1215</a> _nu_pt = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1496">:1496</a> _nu_pt = neutrino.Pt();</td></tr>
<tr><td>nu_purity_from_pfp/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L414">:414</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L316">:316</a> nu_purity_from_pfp = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L376">:376</a> nu_purity_from_pfp = nu_completeness_from_pfp / total_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L420">:420</a> nu_purity_from_pfp = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>nu_totalCharge/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L390">:390</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L216">:216</a> _nu_totalCharge = slice.m_totalCharge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L410">:410</a> _nu_totalCharge = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>obvious/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L302">:302</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L88">:88</a> int   _obvious; // is the best score an obvious?</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L261">:261</a> _obvious = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L264">:264</a> else { _obvious  = 0; }</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc:114</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L152">:152</a> _obvious = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L222">:222</a> _obvious = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L223">:223</a> if ( ObviousCosmic(pfp_track_assn_v.at(p)) ) _obvious = 1;</td></tr>
<tr><td>obvious_cosmics/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L294">:294</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L165">:165</a> _obvious_cosmics = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L262">:262</a> _obvious_cosmics += 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L312">:312</a> _obvious_cosmics = 0;</td></tr>
<tr><td>obvious_endx/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L299">:299</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L273">:273</a> _obvious_endx = end.X();</td></tr>
<tr><td>obvious_endy/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L300">:300</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L274">:274</a> _obvious_endy = end.Y();</td></tr>
<tr><td>obvious_endz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L301">:301</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L275">:275</a> _obvious_endz = end.Z();</td></tr>
<tr><td>obvious_flashmatch_score/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L292">:292</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L164">:164</a> _obvious_flashmatch_score = 1e5;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L266">:266</a> _obvious_flashmatch_score = _score;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L310">:310</a> _obvious_flashmatch_score = 1e6;</td></tr>
<tr><td>obvious_startx/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L296">:296</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L270">:270</a> _obvious_startx = vtx.X();</td></tr>
<tr><td>obvious_starty/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L297">:297</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L271">:271</a> _obvious_starty = vtx.Y();</td></tr>
<tr><td>obvious_startz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L298">:298</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L272">:272</a> _obvious_startz = vtx.Z();</td></tr>
<tr><td>obvious_trklen/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L295">:295</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L166">:166</a> _obvious_trklen  = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L265">:265</a> _obvious_trklen = trk-&gt;Length();</td></tr>
<tr><td>opchannel (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L393">:393</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>opfilter_pe_beam/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1006">:1006</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L442">:442</a> _opfilter_pe_beam = CommonOpticalFilter_h-&gt;PE_Beam();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L465">:465</a> _opfilter_pe_beam = CommonOpticalFilter_h-&gt;PE_Beam();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1249">:1249</a> _opfilter_pe_beam = 0.;</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:85</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L103">:103</a> _opfilter_pe_beam     = CommonOpticalFilter_h-&gt;PE_Beam();</td></tr>
<tr><td>opfilter_pe_beam_tot/F</td>
<td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L86">:86</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L104">:104</a> _opfilter_pe_beam_tot = CommonOpticalFilter_h-&gt;PE_Beam_Total();</td></tr>
<tr><td rowspan=2>opfilter_pe_veto/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1007">:1007</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L443">:443</a> _opfilter_pe_veto = CommonOpticalFilter_h-&gt;PE_Veto();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L466">:466</a> _opfilter_pe_veto = CommonOpticalFilter_h-&gt;PE_Veto();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1250">:1250</a> _opfilter_pe_veto = 0.;</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:87</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L105">:105</a> _opfilter_pe_veto     = CommonOpticalFilter_h-&gt;PE_Veto();</td></tr>
<tr><td>opfilter_pe_veto_tot/F</td>
<td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L88">:88</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L106">:106</a> _opfilter_pe_veto_tot = CommonOpticalFilter_h-&gt;PE_Veto_Total();</td></tr>
<tr><td>ophit_plane (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L401">:401</a></td>
<td></td>
<td></td></tr>
<tr><td>ophit_time (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L402">:402</a></td>
<td></td>
<td></td></tr>
<tr><td>ophit_wire (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L399">:399</a></td>
<td></td>
<td></td></tr>
<tr><td>ophit_wire_cm (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L400">:400</a></td>
<td></td>
<td></td></tr>
<tr><td>origevnunhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L384">:384</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L298">:298</a> origevnunhits = nOrigNuHits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L300">:300</a> origevnunhits = evnunhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L419">:419</a> origevnunhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td rowspan=2>p/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1839">:1839</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L232">:232</a> float _p;              /**&lt; Total reconstructed momentum, assuming all the tracks are protons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1369">:1369</a> _p = total_p.Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1482">:1482</a> _p = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1029</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L185">:185</a> float _p; /**&lt; Total reconstructed momentum, assuming all the tracks are protons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L785">:785</a> _p = total_p.Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L868">:868</a> _p = 0;</td></tr>
<tr><td>p_assume_muon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1841">:1841</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L233">:233</a> float _p_assume_muon;  /**&lt; Total reconstructed momentum, assuming all the tracks are muons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1371">:1371</a> _p_assume_muon = total_p_mu.Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1484">:1484</a> _p_assume_muon = 0;</td></tr>
<tr><td>p_muon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L1031">:1031</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L186">:186</a> float _p_muon; /**&lt; Total reconstructed momentum, assuming all the tracks are protons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L787">:787</a> _p_muon = total_mu.Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L870">:870</a> _p_muon = 0;</td></tr>
<tr><td>par_decay_px/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1020">:1020</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L185">:185</a> double _par_decay_px;   /**&lt; decay x momentum of parent of the neutrino [beamline coord] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1236">:1236</a> _par_decay_px = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1447">:1447</a> _par_decay_px = flux.fpdpx;</td></tr>
<tr><td>par_decay_py/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1021">:1021</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L186">:186</a> double _par_decay_py;   /**&lt; decay y momentum of parent of the neutrino [beamline coord] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1237">:1237</a> _par_decay_py = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1448">:1448</a> _par_decay_py = flux.fpdpy;</td></tr>
<tr><td>par_decay_pz/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1022">:1022</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L187">:187</a> double _par_decay_pz;   /**&lt; decay z momentum of parent of the neutrino [beamline coord] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1238">:1238</a> _par_decay_pz = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1449">:1449</a> _par_decay_pz = flux.fpdpz;</td></tr>
<tr><td>par_decay_vx/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1017">:1017</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L182">:182</a> double _par_decay_vx;   /**&lt; decay x postition of parent of the neutrino [beamline coord, cm] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1233">:1233</a> _par_decay_vx = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1444">:1444</a> _par_decay_vx = flux.fvx;</td></tr>
<tr><td>par_decay_vy/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1018">:1018</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L183">:183</a> double _par_decay_vy;   /**&lt; decay y postition of parent of the neutrino [beamline coord, cm] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1234">:1234</a> _par_decay_vy = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1445">:1445</a> _par_decay_vy = flux.fvy;</td></tr>
<tr><td>par_decay_vz/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1019">:1019</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L184">:184</a> double _par_decay_vz;   /**&lt; decay z postition of parent of the neutrino [beamline coord, cm] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1235">:1235</a> _par_decay_vz = std::numeric_limits&lt;double&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1446">:1446</a> _par_decay_vz = flux.fvz;</td></tr>
<tr><td>pass/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1138">:1138</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L251">:251</a> int _pass;    // does the slice pass the selection</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L991">:991</a> _pass = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1246">:1246</a> _pass = 0;</td></tr>
<tr><td>pe (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L398">:398</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L272">:272</a> if(pe.size()!=0){</td></tr>
<tr><td rowspan=3>peHypothesis ("std::vector<float>")</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L126">:126</a></td>
<td></td>
<td></td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc:116</td>
<td></td>
<td></td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:130</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L289">:289</a> _peHypothesis_mucs = _peHypothesis;</td></tr>
<tr><td>peHypothesisCosmic ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L305">:305</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L267">:267</a> _peHypothesisCosmic = _peHypothesis;</td></tr>
<tr><td>peHypothesisNu ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L304">:304</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L243">:243</a> _peHypothesisNu = _peHypothesis;</td></tr>
<tr><td>peHypothesisSpectrum ("std::vector< float >")</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L332">:332</a></td>
<td></td>
<td></td></tr>
<tr><td>peHypothesis_acpt ("std::vector<float>")</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L141">:141</a></td>
<td></td>
<td></td></tr>
<tr><td>peHypothesis_mucs ("std::vector<float>")</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L148">:148</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L289">:289</a> _peHypothesis_mucs = _peHypothesis;</td></tr>
<tr><td>peSpectrum ("std::vector< float >")</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L331">:331</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=4>peSpectrum ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ObviousCosmicFlashMatching_tool.cc#L303">:303</a></td>
<td></td>
<td></td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc:125</td>
<td></td>
<td></td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc:115</td>
<td></td>
<td></td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:129</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L290">:290</a> _peSpectrum_mucs = _peSpectrum;</td></tr>
<tr><td>peSpectrum_acpt ("std::vector<float>")</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L140">:140</a></td>
<td></td>
<td></td></tr>
<tr><td>peSpectrum_mucs ("std::vector<float>")</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L147">:147</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L290">:290</a> _peSpectrum_mucs = _peSpectrum;</td></tr>
<tr><td>peaktime (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L394">:394</a></td>
<td></td>
<td></td></tr>
<tr><td>pfgamnhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L410">:410</a></td>
<td></td>
<td></td></tr>
<tr><td>pflepnhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L405">:405</a></td>
<td></td>
<td></td></tr>
<tr><td>pfneunhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L409">:409</a></td>
<td></td>
<td></td></tr>
<tr><td>pfnhits ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1161">:1161</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L259">:259</a> std::vector&lt;int&gt; pfnhits;        // number of hits in pfp</td>
<td></td></tr>
<tr><td>pfnplanehits_U ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1162">:1162</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L260">:260</a> std::vector&lt;int&gt; pfnplanehits_U; // number of hits in pfp plane U</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L760">:760</a> pfnplanehits_U.back() += nhits;</td></tr>
<tr><td>pfnplanehits_V ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1163">:1163</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L261">:261</a> std::vector&lt;int&gt; pfnplanehits_V; // number of hits in pfp plane V</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L767">:767</a> pfnplanehits_V.back() += nhits;</td></tr>
<tr><td>pfnplanehits_Y ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1164">:1164</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L262">:262</a> std::vector&lt;int&gt; pfnplanehits_Y; // number of hits in pfp plane Y</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L774">:774</a> pfnplanehits_Y.back() += nhits;</td></tr>
<tr><td>pfnunhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L404">:404</a></td>
<td></td>
<td></td></tr>
<tr><td>pfothnhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L411">:411</a></td>
<td></td>
<td></td></tr>
<tr><td>pfp_generation_v ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1150">:1150</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L271">:271</a> std::vector&lt;uint&gt; _generation;    // generation, 1 is primary</td>
<td></td></tr>
<tr><td>pfp_n_descendents_v ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1153">:1153</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L274">:274</a> std::vector&lt;uint&gt; _n_descendents; // number of descendents (daughters + granddaughters + ...)</td>
<td></td></tr>
<tr><td>pfp_shr_daughters_v ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1152">:1152</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L272">:272</a> std::vector&lt;uint&gt; _shr_daughters; // number of shower daughters</td>
<td></td></tr>
<tr><td>pfp_slice_idx ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1104">:1104</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L220">:220</a> std::vector&lt;int&gt; _pfp_slice_idx; /**&lt; index of PFP is vector of PFPs in nu slice */</td>
<td></td></tr>
<tr><td>pfp_trk_daughters_v ("std::vector< uint >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1151">:1151</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L273">:273</a> std::vector&lt;uint&gt; _trk_daughters; // number of track daughters</td>
<td></td></tr>
<tr><td>pfp_vtx_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1154">:1154</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L275">:275</a> std::vector&lt;float&gt; _pfp_vtx_x;    // x position of particle vertex</td>
<td></td></tr>
<tr><td>pfp_vtx_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1155">:1155</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L276">:276</a> std::vector&lt;float&gt; _pfp_vtx_y;    // y position of particle vertex</td>
<td></td></tr>
<tr><td>pfp_vtx_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1156">:1156</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L277">:277</a> std::vector&lt;float&gt; _pfp_vtx_z;    // z position of particle vertex</td>
<td></td></tr>
<tr><td>pfpdg ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1160">:1160</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L258">:258</a> std::vector&lt;int&gt; pfpdg;          // PDG code of pfp in slice</td>
<td></td></tr>
<tr><td>pfpi0nhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L408">:408</a></td>
<td></td>
<td></td></tr>
<tr><td>pfpi1nhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L407">:407</a></td>
<td></td>
<td></td></tr>
<tr><td>pfpplanesubclusters_U ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1165">:1165</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L761">:761</a> pfpplanesubclusters_U.back() += nclus;</td></tr>
<tr><td>pfpplanesubclusters_V ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1166">:1166</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L768">:768</a> pfpplanesubclusters_V.back() += nclus;</td></tr>
<tr><td>pfpplanesubclusters_Y ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1167">:1167</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L775">:775</a> pfpplanesubclusters_Y.back() += nclus;</td></tr>
<tr><td>pfpplanesubhitfracmax_U ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1168">:1168</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L762">:762</a> pfpplanesubhitfracmax_U.back() = hitfracmax;</td></tr>
<tr><td>pfpplanesubhitfracmax_V ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1169">:1169</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L769">:769</a> pfpplanesubhitfracmax_V.back() = hitfracmax;</td></tr>
<tr><td>pfpplanesubhitfracmax_Y ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1170">:1170</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L776">:776</a> pfpplanesubhitfracmax_Y.back() = hitfracmax;</td></tr>
<tr><td>pfppur/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L137">:137</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L354">:354</a> _pfppur = PFPmatch.second;</td></tr>
<tr><td>pfppur1/F</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L145">:145</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L122">:122</a> _pfppur1 = _pfppur2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L403">:403</a> _pfppur1 = _clspur1 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L405">:405</a> _pfppur1 = PFPmatch1.second / _hitpfp1;</td></tr>
<tr><td>pfppur2/F</td>
<td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L150">:150</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L122">:122</a> _pfppur1 = _pfppur2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L425">:425</a> _pfppur2 = _clspur2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L427">:427</a> _pfppur2 = PFPmatch2.second / _hitpfp2;</td></tr>
<tr><td>pfpronhits (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L406">:406</a></td>
<td></td>
<td></td></tr>
<tr><td>pi0_c/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1079">:1079</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L202">:202</a> float _pi0_e, _pi0_p, _pi0_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1293">:1293</a> _pi0_c = 0;</td></tr>
<tr><td>pi0_dedx1_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L618">:618</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L444">:444</a> _pi0_dedx1_U    = shr1-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L799">:799</a> _pi0_dedx1_U = -1;</td></tr>
<tr><td>pi0_dedx1_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L612">:612</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L442">:442</a> _pi0_dedx1_V    = shr1-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L795">:795</a> _pi0_dedx1_V = -1;</td></tr>
<tr><td>pi0_dedx1_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L606">:606</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L440">:440</a> _pi0_dedx1_Y    = shr1-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L791">:791</a> _pi0_dedx1_Y = -1;</td></tr>
<tr><td>pi0_dedx1_fit_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L620">:620</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L419">:419</a> _pi0_dedx1_fit_U = searchingfornues::GetdEdxfromdQdx(_pi0_dedx1_fit_U, shr1-&gt;ShowerStart()[0], shr1-&gt;ShowerStart()[2], shr1-&gt;ShowerStart()[2], 2.1, fADCtoE[0] );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L782">:782</a> _pi0_dedx1_fit_U = 0;</td></tr>
<tr><td>pi0_dedx1_fit_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L614">:614</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L424">:424</a> _pi0_dedx1_fit_V = searchingfornues::GetdEdxfromdQdx(_pi0_dedx1_fit_V, shr1-&gt;ShowerStart()[0], shr1-&gt;ShowerStart()[2], shr1-&gt;ShowerStart()[2], 2.1, fADCtoE[1] );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L780">:780</a> _pi0_dedx1_fit_V = 0;</td></tr>
<tr><td>pi0_dedx1_fit_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L608">:608</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L429">:429</a> _pi0_dedx1_fit_Y = searchingfornues::GetdEdxfromdQdx(_pi0_dedx1_fit_Y, shr1-&gt;ShowerStart()[0], shr1-&gt;ShowerStart()[2], shr1-&gt;ShowerStart()[2], 2.1, fADCtoE[2] );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L778">:778</a> _pi0_dedx1_fit_Y = 0;</td></tr>
<tr><td>pi0_dedx2_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L619">:619</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L536">:536</a> _pi0_dedx2_U   = shr2-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L800">:800</a> _pi0_dedx2_U = -1;</td></tr>
<tr><td>pi0_dedx2_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L613">:613</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L534">:534</a> _pi0_dedx2_V   = shr2-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L796">:796</a> _pi0_dedx2_V = -1;</td></tr>
<tr><td>pi0_dedx2_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L607">:607</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L532">:532</a> _pi0_dedx2_Y   = shr2-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L792">:792</a> _pi0_dedx2_Y = -1;</td></tr>
<tr><td>pi0_dedx2_fit_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L621">:621</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L505">:505</a> _pi0_dedx2_fit_U = searchingfornues::GetdEdxfromdQdx(_pi0_dedx2_fit_U, shr2-&gt;ShowerStart()[0], shr2-&gt;ShowerStart()[2], shr2-&gt;ShowerStart()[2], 2.1, fADCtoE[0] );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L783">:783</a> _pi0_dedx2_fit_U = 0;</td></tr>
<tr><td>pi0_dedx2_fit_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L615">:615</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L513">:513</a> _pi0_dedx2_fit_V = searchingfornues::GetdEdxfromdQdx(_pi0_dedx2_fit_V, shr2-&gt;ShowerStart()[0], shr2-&gt;ShowerStart()[2], shr2-&gt;ShowerStart()[2], 2.1, fADCtoE[1] );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L781">:781</a> _pi0_dedx2_fit_V = 0;</td></tr>
<tr><td>pi0_dedx2_fit_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L609">:609</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L520">:520</a> _pi0_dedx2_fit_Y = searchingfornues::GetdEdxfromdQdx(_pi0_dedx2_fit_Y, shr2-&gt;ShowerStart()[0], shr2-&gt;ShowerStart()[2], shr2-&gt;ShowerStart()[2], 2.1, fADCtoE[2] );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L779">:779</a> _pi0_dedx2_fit_Y = 0;</td></tr>
<tr><td>pi0_dir1_x/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L600">:600</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L445">:445</a> _pi0_dir1_x     = shr1-&gt;Direction()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L771">:771</a> _pi0_dir1_x = 0;</td></tr>
<tr><td>pi0_dir1_y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L601">:601</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L446">:446</a> _pi0_dir1_y     = shr1-&gt;Direction()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L772">:772</a> _pi0_dir1_y = 0;</td></tr>
<tr><td>pi0_dir1_z/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L602">:602</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L447">:447</a> _pi0_dir1_z     = shr1-&gt;Direction()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L773">:773</a> _pi0_dir1_z = 0;</td></tr>
<tr><td>pi0_dir2_x/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L603">:603</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L537">:537</a> _pi0_dir2_x    = shr2-&gt;Direction()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L774">:774</a> _pi0_dir2_x = 0;</td></tr>
<tr><td>pi0_dir2_y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L604">:604</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L538">:538</a> _pi0_dir2_y    = shr2-&gt;Direction()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L775">:775</a> _pi0_dir2_y = 0;</td></tr>
<tr><td>pi0_dir2_z/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L605">:605</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L539">:539</a> _pi0_dir2_z    = shr2-&gt;Direction()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L776">:776</a> _pi0_dir2_z = 0;</td></tr>
<tr><td>pi0_dot1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L596">:596</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L438">:438</a> _pi0_dot1       = vtxcompat1.first;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L785">:785</a> _pi0_dot1 = -1;</td></tr>
<tr><td>pi0_dot2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L597">:597</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L530">:530</a> _pi0_dot2      = vtxcompat2.first;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L786">:786</a> _pi0_dot2 = -1;</td></tr>
<tr><td>pi0_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1078">:1078</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L202">:202</a> float _pi0_e, _pi0_p, _pi0_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1291">:1291</a> _pi0_e = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1569">:1569</a> _pi0_e = part.Momentum(0).E();</td></tr>
<tr><td>pi0_energy1_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L616">:616</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L443">:443</a> _pi0_energy1_U  = shr1-&gt;Energy()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L797">:797</a> _pi0_energy1_U = -1;</td></tr>
<tr><td>pi0_energy1_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L610">:610</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L441">:441</a> _pi0_energy1_V  = shr1-&gt;Energy()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L793">:793</a> _pi0_energy1_V = -1;</td></tr>
<tr><td>pi0_energy1_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L598">:598</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L439">:439</a> _pi0_energy1_Y  = shr1-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L789">:789</a> _pi0_energy1_Y = -1;</td></tr>
<tr><td>pi0_energy2_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L617">:617</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L535">:535</a> _pi0_energy2_U = shr2-&gt;Energy()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L798">:798</a> _pi0_energy2_U = -1;</td></tr>
<tr><td>pi0_energy2_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L611">:611</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L533">:533</a> _pi0_energy2_V = shr2-&gt;Energy()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L794">:794</a> _pi0_energy2_V = -1;</td></tr>
<tr><td>pi0_energy2_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L599">:599</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L531">:531</a> _pi0_energy2_Y = shr2-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L790">:790</a> _pi0_energy2_Y = -1;</td></tr>
<tr><td>pi0_gammadot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L624">:624</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L541">:541</a> _pi0_gammadot = shr1-&gt;Direction().Dot(shr2-&gt;Direction());<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L806">:806</a> _pi0_gammadot = -1;</td></tr>
<tr><td>pi0_mass_U/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L627">:627</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L544">:544</a> _pi0_mass_U = sqrt( 2 * _pi0_energy1_U * _pi0_energy2_U * (1 - _pi0_gammadot ) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L809">:809</a> _pi0_mass_U = -1;</td></tr>
<tr><td>pi0_mass_V/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L626">:626</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L543">:543</a> _pi0_mass_V = sqrt( 2 * _pi0_energy1_V * _pi0_energy2_V * (1 - _pi0_gammadot ) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L808">:808</a> _pi0_mass_V = -1;</td></tr>
<tr><td>pi0_mass_Y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L625">:625</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L542">:542</a> _pi0_mass_Y = sqrt( 2 * _pi0_energy1_Y * _pi0_energy2_Y * (1 - _pi0_gammadot ) );<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L807">:807</a> _pi0_mass_Y = -1;</td></tr>
<tr><td>pi0_mcgamma0_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L577">:577</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L729">:729</a> _pi0_mcgamma0_e = mcp.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L758">:758</a> _pi0_mcgamma0_e = 0;</td></tr>
<tr><td>pi0_mcgamma0_px/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L578">:578</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L731">:731</a> _pi0_mcgamma0_px = _pi0_mcgamma0_mom.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L759">:759</a> _pi0_mcgamma0_px = 0;</td></tr>
<tr><td>pi0_mcgamma0_py/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L579">:579</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L732">:732</a> _pi0_mcgamma0_py = _pi0_mcgamma0_mom.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L760">:760</a> _pi0_mcgamma0_py = 0;</td></tr>
<tr><td>pi0_mcgamma0_pz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L580">:580</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L733">:733</a> _pi0_mcgamma0_pz = _pi0_mcgamma0_mom.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L761">:761</a> _pi0_mcgamma0_pz = 0;</td></tr>
<tr><td>pi0_mcgamma1_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L583">:583</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L737">:737</a> _pi0_mcgamma1_e = mcp.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L762">:762</a> _pi0_mcgamma1_e = 0;</td></tr>
<tr><td>pi0_mcgamma1_px/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L584">:584</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L739">:739</a> _pi0_mcgamma1_px = _pi0_mcgamma1_mom.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L763">:763</a> _pi0_mcgamma1_px = 0;</td></tr>
<tr><td>pi0_mcgamma1_py/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L585">:585</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L740">:740</a> _pi0_mcgamma1_py = _pi0_mcgamma1_mom.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L764">:764</a> _pi0_mcgamma1_py = 0;</td></tr>
<tr><td>pi0_mcgamma1_pz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L586">:586</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L741">:741</a> _pi0_mcgamma1_pz = _pi0_mcgamma1_mom.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L765">:765</a> _pi0_mcgamma1_pz = 0;</td></tr>
<tr><td>pi0_mcrcdot0/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L581">:581</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L94">:94</a> float _pi0_mcrcdot0, _pi0_mcrcdot1; // dot product between MC gamma and RC gamma. Each MC gamma matched to best RC gamma</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L322">:322</a> _pi0_mcrcdot0 = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L549">:549</a> _pi0_mcrcdot0 = dot1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L561">:561</a> _pi0_mcrcdot0 = dot2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L768">:768</a> _pi0_mcrcdot0 = -1;</td></tr>
<tr><td>pi0_mcrcdot1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L587">:587</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L94">:94</a> float _pi0_mcrcdot0, _pi0_mcrcdot1; // dot product between MC gamma and RC gamma. Each MC gamma matched to best RC gamma</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L327">:327</a> _pi0_mcrcdot1 = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L554">:554</a> _pi0_mcrcdot1 = dot1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L566">:566</a> _pi0_mcrcdot1 = dot2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L769">:769</a> _pi0_mcrcdot1 = -1;</td></tr>
<tr><td>pi0_mcrce0/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L582">:582</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L95">:95</a> float _pi0_mcrce0, _pi0_mcrce1; // energy of reconstructed photon associated to the MC one</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L323">:323</a> _pi0_mcrce0   = shr-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L550">:550</a> _pi0_mcrce0   = shr1-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L562">:562</a> _pi0_mcrce0   = shr2-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L766">:766</a> _pi0_mcrce0 = 0;</td></tr>
<tr><td>pi0_mcrce1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L588">:588</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L95">:95</a> float _pi0_mcrce0, _pi0_mcrce1; // energy of reconstructed photon associated to the MC one</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L328">:328</a> _pi0_mcrce1   = shr-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L555">:555</a> _pi0_mcrce1   = shr1-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L567">:567</a> _pi0_mcrce1   = shr2-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L767">:767</a> _pi0_mcrce1 = 0;</td></tr>
<tr><td>pi0_ngamma/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L593">:593</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L801">:801</a> _pi0_ngamma = 0;</td></tr>
<tr><td>pi0_nshower/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L591">:591</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L637">:637</a> _pi0_nshower = std::numeric_limits&lt;int&gt;::min();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L803">:803</a> _pi0_nshower = 0;</td></tr>
<tr><td>pi0_ntrack/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L592">:592</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L638">:638</a> _pi0_ntrack  = std::numeric_limits&lt;int&gt;::min();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L802">:802</a> _pi0_ntrack = 0;</td></tr>
<tr><td>pi0_p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1080">:1080</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L202">:202</a> float _pi0_e, _pi0_p, _pi0_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1292">:1292</a> _pi0_p = 0;</td></tr>
<tr><td>pi0_radlen1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L594">:594</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L437">:437</a> _pi0_radlen1    = vtxcompat1.second;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L787">:787</a> _pi0_radlen1 = -1;</td></tr>
<tr><td>pi0_radlen2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L595">:595</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L529">:529</a> _pi0_radlen2   = vtxcompat2.second;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L788">:788</a> _pi0_radlen2 = -1;</td></tr>
<tr><td>pi0_rc_vtx_x/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L628">:628</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L117">:117</a> float _pi0_rc_vtx_x, _pi0_rc_vtx_y, _pi0_rc_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L275">:275</a> _pi0_rc_vtx_x = nuvtx.X();</td></tr>
<tr><td>pi0_rc_vtx_y/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L629">:629</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L117">:117</a> float _pi0_rc_vtx_x, _pi0_rc_vtx_y, _pi0_rc_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L276">:276</a> _pi0_rc_vtx_y = nuvtx.Y();</td></tr>
<tr><td>pi0_rc_vtx_z/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L630">:630</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L117">:117</a> float _pi0_rc_vtx_x, _pi0_rc_vtx_y, _pi0_rc_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L277">:277</a> _pi0_rc_vtx_z = nuvtx.Z();</td></tr>
<tr><td>pi0_shrscore1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L622">:622</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L359">:359</a> _pi0_shrscore1 = searchingfornues::GetTrackShowerScore(slice_pfp_v.at(i1));<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L804">:804</a> _pi0_shrscore1 = -1;</td></tr>
<tr><td>pi0_shrscore2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0Tagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L623">:623</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L360">:360</a> _pi0_shrscore2 = searchingfornues::GetTrackShowerScore(slice_pfp_v.at(i2));<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0Tagger_tool.cc#L805">:805</a> _pi0_shrscore2 = -1;</td></tr>
<tr><td>pi0truth_elec_dist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L366">:366</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L237">:237</a> _pi0truth_elec_dist = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L334">:334</a> _pi0truth_elec_dist = d;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L432">:432</a> _pi0truth_elec_dist = 0;</td></tr>
<tr><td>pi0truth_elec_edep/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L364">:364</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L235">:235</a> _pi0truth_elec_edep = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L331">:331</a> _pi0truth_elec_edep = edep;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L430">:430</a> _pi0truth_elec_edep = 0;</td></tr>
<tr><td>pi0truth_elec_etot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L365">:365</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L236">:236</a> _pi0truth_elec_etot = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L332">:332</a> _pi0truth_elec_etot = etot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L431">:431</a> _pi0truth_elec_etot = 0;</td></tr>
<tr><td>pi0truth_elec_parent/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L367">:367</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L234">:234</a> _pi0truth_elec_parent = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L333">:333</a> _pi0truth_elec_parent = mcs.MotherPdgCode();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L429">:429</a> _pi0truth_elec_parent = 0;</td></tr>
<tr><td>pi0truth_evt/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L393">:393</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L160">:160</a> _pi0truth_evt = e.event();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L413">:413</a> _pi0truth_evt = 0;</td></tr>
<tr><td>pi0truth_gamma1_dist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L372">:372</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L304">:304</a> _pi0truth_gamma1_dist = dg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L408">:408</a> _pi0truth_gamma1_dist = 0;</td></tr>
<tr><td>pi0truth_gamma1_edep/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L370">:370</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L207">:207</a> _pi0truth_gamma1_edep = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L209">:209</a> _pi0truth_gamma1_edep = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L295">:295</a> _pi0truth_gamma1_edep = edep;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L403">:403</a> _pi0truth_gamma1_edep = 0;</td></tr>
<tr><td>pi0truth_gamma1_elec1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L373">:373</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L91">:91</a> float _pi0truth_gamma1_elec1; // truth energy of 1st daughter electron</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L211">:211</a> _pi0truth_gamma1_elec1 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L297">:297</a> _pi0truth_gamma1_elec1 = d0.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L401">:401</a> _pi0truth_gamma1_elec1 = 0;</td></tr>
<tr><td>pi0truth_gamma1_elec2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L374">:374</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L92">:92</a> float _pi0truth_gamma1_elec2; // truth energy of 2nd daughter electron</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L212">:212</a> _pi0truth_gamma1_elec2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L299">:299</a> _pi0truth_gamma1_elec2 = d1.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L402">:402</a> _pi0truth_gamma1_elec2 = 0;</td></tr>
<tr><td>pi0truth_gamma1_etot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L371">:371</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L208">:208</a> _pi0truth_gamma1_etot = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L294">:294</a> _pi0truth_gamma1_etot = etot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L404">:404</a> _pi0truth_gamma1_etot = 0;</td></tr>
<tr><td>pi0truth_gamma1_tid/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L369">:369</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L84">:84</a> int   _pi0truth_gamma1_tid; // track-id of the gamma</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L206">:206</a> _pi0truth_gamma1_tid  = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L293">:293</a> _pi0truth_gamma1_tid  = MCSID;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L400">:400</a> _pi0truth_gamma1_tid = 0;</td></tr>
<tr><td>pi0truth_gamma1_xpos/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L375">:375</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L88">:88</a> float _pi0truth_gamma1_xpos; // position in x of MCShower (after SCE mapping, i.e. where it appears to be in reco)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L213">:213</a> _pi0truth_gamma1_xpos = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L223">:223</a> _pi0truth_gamma1_xpos = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L300">:300</a> _pi0truth_gamma1_xpos = xg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L405">:405</a> _pi0truth_gamma1_xpos = 0;</td></tr>
<tr><td>pi0truth_gamma1_ypos/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L376">:376</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L89">:89</a> float _pi0truth_gamma1_ypos; // position in y of MCShower (after SCE mapping, i.e. where it appears to be in reco)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L214">:214</a> _pi0truth_gamma1_ypos = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L224">:224</a> _pi0truth_gamma1_ypos = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L301">:301</a> _pi0truth_gamma1_ypos = yg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L406">:406</a> _pi0truth_gamma1_ypos = 0;</td></tr>
<tr><td>pi0truth_gamma1_zpos/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L377">:377</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L90">:90</a> float _pi0truth_gamma1_zpos; // position in z of MCShower (after SCE mapping, i.e. where it appears to be in reco)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L215">:215</a> _pi0truth_gamma1_zpos = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L225">:225</a> _pi0truth_gamma1_zpos = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L302">:302</a> _pi0truth_gamma1_zpos = zg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L407">:407</a> _pi0truth_gamma1_zpos = 0;</td></tr>
<tr><td>pi0truth_gamma2_dist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L382">:382</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L210">:210</a> _pi0truth_gamma2_dist = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L220">:220</a> _pi0truth_gamma2_dist = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L291">:291</a> _pi0truth_gamma2_dist = _pi0truth_gamma1_dist;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L322">:322</a> _pi0truth_gamma2_dist = dg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L409">:409</a> _pi0truth_gamma2_dist = 0;</td></tr>
<tr><td>pi0truth_gamma2_edep/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L380">:380</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L219">:219</a> _pi0truth_gamma2_edep = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L284">:284</a> _pi0truth_gamma2_edep = _pi0truth_gamma1_edep;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L313">:313</a> _pi0truth_gamma2_edep = edep;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L418">:418</a> _pi0truth_gamma2_edep = 0;</td></tr>
<tr><td>pi0truth_gamma2_elec1/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L383">:383</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L101">:101</a> float _pi0truth_gamma2_elec1; // truth energy of 1st daughter electron</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L221">:221</a> _pi0truth_gamma2_elec1 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L285">:285</a> _pi0truth_gamma2_elec1 = _pi0truth_gamma1_elec1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L315">:315</a> _pi0truth_gamma2_elec1 = d0.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L416">:416</a> _pi0truth_gamma2_elec1 = 0;</td></tr>
<tr><td>pi0truth_gamma2_elec2/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L384">:384</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L102">:102</a> float _pi0truth_gamma2_elec2; // truth energy of 2nd daughter electron</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L222">:222</a> _pi0truth_gamma2_elec2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L286">:286</a> _pi0truth_gamma2_elec2 = _pi0truth_gamma1_elec2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L317">:317</a> _pi0truth_gamma2_elec2 = d1.E(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L417">:417</a> _pi0truth_gamma2_elec2 = 0;</td></tr>
<tr><td>pi0truth_gamma2_etot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L381">:381</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L218">:218</a> _pi0truth_gamma2_etot = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L283">:283</a> _pi0truth_gamma2_etot = _pi0truth_gamma1_etot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L312">:312</a> _pi0truth_gamma2_etot = etot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L419">:419</a> _pi0truth_gamma2_etot = 0;</td></tr>
<tr><td>pi0truth_gamma2_tid/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L379">:379</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L217">:217</a> _pi0truth_gamma2_tid  = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L282">:282</a> _pi0truth_gamma2_tid  = _pi0truth_gamma1_tid;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L311">:311</a> _pi0truth_gamma2_tid  = MCSID;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L415">:415</a> _pi0truth_gamma2_tid = 0;</td></tr>
<tr><td>pi0truth_gamma2_xpos/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L385">:385</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L98">:98</a> float _pi0truth_gamma2_xpos; // position in x of MCShower (after SCE mapping, i.e. where it appears to be in reco)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L287">:287</a> _pi0truth_gamma2_xpos = _pi0truth_gamma1_xpos;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L318">:318</a> _pi0truth_gamma2_xpos = xg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L420">:420</a> _pi0truth_gamma2_xpos = 0;</td></tr>
<tr><td>pi0truth_gamma2_ypos/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L386">:386</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L99">:99</a> float _pi0truth_gamma2_ypos; // position in y of MCShower (after SCE mapping, i.e. where it appears to be in reco)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L288">:288</a> _pi0truth_gamma2_ypos = _pi0truth_gamma1_ypos;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L319">:319</a> _pi0truth_gamma2_ypos = yg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L421">:421</a> _pi0truth_gamma2_ypos = 0;</td></tr>
<tr><td>pi0truth_gamma2_zpos/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L387">:387</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L100">:100</a> float _pi0truth_gamma2_zpos; // position in z of MCShower (after SCE mapping, i.e. where it appears to be in reco)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L289">:289</a> _pi0truth_gamma2_zpos = _pi0truth_gamma1_zpos;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L320">:320</a> _pi0truth_gamma2_zpos = zg;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L422">:422</a> _pi0truth_gamma2_zpos = 0;</td></tr>
<tr><td>pi0truth_gamma_parent/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L362">:362</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L229">:229</a> _pi0truth_gamma_parent = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L341">:341</a> _pi0truth_gamma_parent = mcs.MotherPdgCode();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L424">:424</a> _pi0truth_gamma_parent = 0;</td></tr>
<tr><td>pi0truth_gammadot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L389">:389</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L227">:227</a> _pi0truth_gammadot = -2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L306">:306</a> _pi0truth_gammadot = dir1.Dot(dir2) / (dir1.Mag() * dir2.Mag());<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L410">:410</a> _pi0truth_gammadot = 0;</td></tr>
<tr><td>pi0truth_run/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L391">:391</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L162">:162</a> _pi0truth_run = e.run();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L411">:411</a> _pi0truth_run = 0;</td></tr>
<tr><td>pi0truth_sub/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L392">:392</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L161">:161</a> _pi0truth_sub = e.subRun();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/Pi0TruthAnalysis_tool.cc#L412">:412</a> _pi0truth_sub = 0;</td></tr>
<tr><td>pion_c/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1093">:1093</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L209">:209</a> float _pion_e, _pion_p, _pion_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1298">:1298</a> _pion_c = 0;</td></tr>
<tr><td>pion_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1092">:1092</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L209">:209</a> float _pion_e, _pion_p, _pion_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1296">:1296</a> _pion_e = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1602">:1602</a> _pion_e = part.Momentum(0).E();</td></tr>
<tr><td>pion_p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1094">:1094</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L209">:209</a> float _pion_e, _pion_p, _pion_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1297">:1297</a> _pion_p = 0;</td></tr>
<tr><td>pitch_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L910">:910</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1218">:1218</a> _pitch_u = calo-&gt;TrkPitchVec();</td></tr>
<tr><td>pitch_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L911">:911</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1245">:1245</a> _pitch_v = calo-&gt;TrkPitchVec();</td></tr>
<tr><td>pitch_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L912">:912</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1272">:1272</a> _pitch_y = calo-&gt;TrkPitchVec();</td></tr>
<tr><td rowspan=2>plane/I</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L172">:172</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L135">:135</a> _plane = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L397">:397</a> _plane = (gaushit_hit_v.at(0))-&gt;WireID().Plane;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:152</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L189">:189</a> _plane = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L381">:381</a> _plane = (gaushit_hit_v.at(0))-&gt;WireID().Plane;</td></tr>
<tr><td>pot/F</td>
<td>SubRun</td>
<td>Selection/NeutrinoSelectionFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L178">:178</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L89">:89</a> float _pot;  // The total amount of POT for the current sub run</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L415">:415</a> _pot = subrun.getByLabel(fMCTproducer, potSummaryHandle) ? static_cast&lt;float&gt;(potSummaryHandle-&gt;totpot) : 0.f;</td></tr>
<tr><td>ppfx_cv/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L509">:509</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L322">:322</a> if(evtwgt_map.find(&quot;ppfx_cv_UBPPFXCV&quot;) != evtwgt_map.end()) _ppfx_cv = evtwgt_map.find(&quot;ppfx_cv_UBPPFXCV&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L559">:559</a> _ppfx_cv = -1;</td></tr>
<tr><td>proton_c/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1087">:1087</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L206">:206</a> float _proton_e, _proton_p, _proton_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L868">:868</a> _proton_c = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1308">:1308</a> _proton_c = 0;</td></tr>
<tr><td>proton_e/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1086">:1086</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L206">:206</a> float _proton_e, _proton_p, _proton_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1306">:1306</a> _proton_e = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1582">:1582</a> _proton_e = part.Momentum(0).E();</td></tr>
<tr><td>proton_p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1088">:1088</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L206">:206</a> float _proton_e, _proton_p, _proton_c; /**&lt; energy, purity, completeness. */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L867">:867</a> _proton_p = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1307">:1307</a> _proton_p = 0;</td></tr>
<tr><td>protonenergy/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L179">:179</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L141">:141</a> _protonenergy = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L425">:425</a> _protonenergy = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L427">:427</a> _protonenergy = Proton_v.at(btpart).e;</td></tr>
<tr><td rowspan=2>pt/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1838">:1838</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L230">:230</a> float _pt;             /**&lt; Total reconstructed transverse momentum, assuming all the tracks are protons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1368">:1368</a> _pt = total_p.Perp();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1481">:1481</a> _pt = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1028</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L183">:183</a> float _pt; /**&lt; Total reconstructed transverse momentum, assuming all the tracks are protons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L784">:784</a> _pt = total_p.Perp();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L867">:867</a> _pt = 0;</td></tr>
<tr><td>pt_assume_muon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1840">:1840</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L231">:231</a> float _pt_assume_muon; /**&lt; Total reconstructed transverse momentum, assuming all the tracks are muons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1370">:1370</a> _pt_assume_muon = total_p_mu.Perp();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1483">:1483</a> _pt_assume_muon = 0;</td></tr>
<tr><td>pt_muon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L1030">:1030</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L184">:184</a> float _pt_muon; /**&lt; Total reconstructed transverse momentum, assuming all the tracks are protons and all the showers are electrons */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L786">:786</a> _pt_muon = total_mu.Perp();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L869">:869</a> _pt_muon = 0;</td></tr>
<tr><td rowspan=2>purity/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L174">:174</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L137">:137</a> _purity = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L400">:400</a> _purity = 0.;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:154</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L191">:191</a> _purity = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L384">:384</a> _purity = 0.;</td></tr>
<tr><td>qmatched/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L184">:184</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L144">:144</a> _qmatched = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L405">:405</a> _qmatched = protonIdx2ChargeMap[  cmatchidx ];</td></tr>
<tr><td>radlen1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L392">:392</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L310">:310</a> _radlen1    = vtxcompat1.second;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L622">:622</a> _radlen1 = -1;</td></tr>
<tr><td>radlen2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L393">:393</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L330">:330</a> _radlen2   = vtxcompat2.second;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L623">:623</a> _radlen2 = -1;</td></tr>
<tr><td rowspan=2>rand_vtx_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L361">:361</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L124">:124</a> Double_t _rand_vtx_x, _rand_vtx_y, _rand_vtx_z; // randomly generated neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L251">:251</a> _rand_vtx_x = rand.Uniform(fidVolMinX,fidVolMaxX);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L421">:421</a> _rand_vtx_x            = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:336</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L119">:119</a> Double_t _rand_vtx_x, _rand_vtx_y, _rand_vtx_z; // randomly generated neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L240">:240</a> _rand_vtx_x = rand.Uniform(fidVolMinX,fidVolMaxX);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L395">:395</a> _rand_vtx_x            = -9999.;</td></tr>
<tr><td rowspan=2>rand_vtx_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L362">:362</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L124">:124</a> Double_t _rand_vtx_x, _rand_vtx_y, _rand_vtx_z; // randomly generated neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L252">:252</a> _rand_vtx_y = rand.Uniform(fidVolMinY,fidVolMaxY);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L422">:422</a> _rand_vtx_y            = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:337</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L119">:119</a> Double_t _rand_vtx_x, _rand_vtx_y, _rand_vtx_z; // randomly generated neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L241">:241</a> _rand_vtx_y = rand.Uniform(fidVolMinY,fidVolMaxY);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L396">:396</a> _rand_vtx_y            = -9999.;</td></tr>
<tr><td rowspan=2>rand_vtx_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L363">:363</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L124">:124</a> Double_t _rand_vtx_x, _rand_vtx_y, _rand_vtx_z; // randomly generated neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L253">:253</a> _rand_vtx_z = rand.Uniform(fidVolMinZ,fidVolMaxZ);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L423">:423</a> _rand_vtx_z            = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:338</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L119">:119</a> Double_t _rand_vtx_x, _rand_vtx_y, _rand_vtx_z; // randomly generated neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L242">:242</a> _rand_vtx_z = rand.Uniform(fidVolMinZ,fidVolMaxZ);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L397">:397</a> _rand_vtx_z            = -9999.;</td></tr>
<tr><td rowspan=2>rc_vtx_x/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L168">:168</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L196">:196</a> _rc_vtx_x = _rc_vtx_y = _rc_vtx_z = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L279">:279</a> _rc_vtx_x = nuvtx.X();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc:420</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L112">:112</a> float _rc_vtx_x, _rc_vtx_y, _rc_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L212">:212</a> _rc_vtx_x = nuvtx.X();</td></tr>
<tr><td rowspan=2>rc_vtx_y/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L169">:169</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L196">:196</a> _rc_vtx_x = _rc_vtx_y = _rc_vtx_z = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L280">:280</a> _rc_vtx_y = nuvtx.Y();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc:421</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L112">:112</a> float _rc_vtx_x, _rc_vtx_y, _rc_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L213">:213</a> _rc_vtx_y = nuvtx.Y();</td></tr>
<tr><td rowspan=2>rc_vtx_z/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L170">:170</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L196">:196</a> _rc_vtx_x = _rc_vtx_y = _rc_vtx_z = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L281">:281</a> _rc_vtx_z = nuvtx.Z();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc:422</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L112">:112</a> float _rc_vtx_x, _rc_vtx_y, _rc_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L214">:214</a> _rc_vtx_z = nuvtx.Z();</td></tr>
<tr><td>reco_e/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1843">:1843</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L235">:235</a> float _reco_e; /**&lt; Reconstructed neutrino energy */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1383">:1383</a> _reco_e = _shr_energy_tot_cali/0.83 + _trk_energy_tot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1486">:1486</a> _reco_e = 0;</td></tr>
<tr><td rowspan=2>reco_nu_vtx_sce_x/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L799">:799</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L413">:413</a> _reco_nu_vtx_sce_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L518">:518</a> _reco_nu_vtx_sce_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L562">:562</a> _reco_nu_vtx_sce_x = _reco_nu_vtx_sce[0];</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1051</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L649">:649</a> _reco_nu_vtx_sce_x = _reco_nu_vtx_sce[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1264">:1264</a> _reco_nu_vtx_sce_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>reco_nu_vtx_sce_y/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L800">:800</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L414">:414</a> _reco_nu_vtx_sce_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L519">:519</a> _reco_nu_vtx_sce_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L563">:563</a> _reco_nu_vtx_sce_y = _reco_nu_vtx_sce[1];</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1052</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L650">:650</a> _reco_nu_vtx_sce_y = _reco_nu_vtx_sce[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1265">:1265</a> _reco_nu_vtx_sce_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>reco_nu_vtx_sce_z/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L801">:801</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L415">:415</a> _reco_nu_vtx_sce_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L520">:520</a> _reco_nu_vtx_sce_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L564">:564</a> _reco_nu_vtx_sce_z = _reco_nu_vtx_sce[2];</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1053</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L651">:651</a> _reco_nu_vtx_sce_z = _reco_nu_vtx_sce[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1266">:1266</a> _reco_nu_vtx_sce_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>reco_nu_vtx_x/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L796">:796</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L410">:410</a> _reco_nu_vtx_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L515">:515</a> _reco_nu_vtx_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L556">:556</a> _reco_nu_vtx_x = nuvtx.X();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1048</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L643">:643</a> _reco_nu_vtx_x = nuvtx.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1261">:1261</a> _reco_nu_vtx_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>reco_nu_vtx_y/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L797">:797</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L411">:411</a> _reco_nu_vtx_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L516">:516</a> _reco_nu_vtx_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L557">:557</a> _reco_nu_vtx_y = nuvtx.Y();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1049</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L644">:644</a> _reco_nu_vtx_y = nuvtx.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1262">:1262</a> _reco_nu_vtx_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>reco_nu_vtx_z/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L798">:798</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L412">:412</a> _reco_nu_vtx_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L517">:517</a> _reco_nu_vtx_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L558">:558</a> _reco_nu_vtx_z = nuvtx.Z();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1050</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L645">:645</a> _reco_nu_vtx_z = nuvtx.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1263">:1263</a> _reco_nu_vtx_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>reco_vtx_x/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L342">:342</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L114">:114</a> Double_t _recoNu_vtx_x, _recoNu_vtx_y, _recoNu_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L246">:246</a> _recoNu_vtx_x = nuvtx.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L404">:404</a> _recoNu_vtx_x      = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:319</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L109">:109</a> Double_t _recoNu_vtx_x, _recoNu_vtx_y, _recoNu_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L235">:235</a> _recoNu_vtx_x = nuvtx.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L378">:378</a> _recoNu_vtx_x      = -9999.;</td></tr>
<tr><td rowspan=2>reco_vtx_y/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L343">:343</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L114">:114</a> Double_t _recoNu_vtx_x, _recoNu_vtx_y, _recoNu_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L247">:247</a> _recoNu_vtx_y = nuvtx.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L405">:405</a> _recoNu_vtx_y      = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:320</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L109">:109</a> Double_t _recoNu_vtx_x, _recoNu_vtx_y, _recoNu_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L236">:236</a> _recoNu_vtx_y = nuvtx.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L379">:379</a> _recoNu_vtx_y      = -9999.;</td></tr>
<tr><td rowspan=2>reco_vtx_z/D</td>
<td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L344">:344</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L114">:114</a> Double_t _recoNu_vtx_x, _recoNu_vtx_y, _recoNu_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L248">:248</a> _recoNu_vtx_z = nuvtx.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L406">:406</a> _recoNu_vtx_z      = -9999.;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CRTApproachSelection_tool.cc:321</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L109">:109</a> Double_t _recoNu_vtx_x, _recoNu_vtx_y, _recoNu_vtx_z; // reco neutrino vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L237">:237</a> _recoNu_vtx_z = nuvtx.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CRTApproachSelection_tool.cc#L380">:380</a> _recoNu_vtx_z      = -9999.;</td></tr>
<tr><td>rr_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L906">:906</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1217">:1217</a> _rr_u = calo-&gt;ResidualRange();</td></tr>
<tr><td>rr_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L907">:907</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1244">:1244</a> _rr_v = calo-&gt;ResidualRange();</td></tr>
<tr><td>rr_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L908">:908</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1271">:1271</a> _rr_y = calo-&gt;ResidualRange();</td></tr>
<tr><td rowspan=12>run/I</td>
<td>EventWeights</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L496">:496</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L152">:152</a> _run = evt.run();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L590">:590</a> _run = -1;</td></tr>
<tr><td>NeutrinoSelectionFilter</td>
<td>Selection/NeutrinoSelectionFilter_module.cc:169</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L214">:214</a> _run = e.run();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L401">:401</a> _run = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>SubRun</td>
<td>Selection/NeutrinoSelectionFilter_module.cc:174</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L87">:87</a> int _run_sr; // The run number</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L419">:419</a> _run_sr = subrun.run();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc:323</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L101">:101</a> int   _run, _sub, _evt;       // event info</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L165">:165</a> _run = e.run();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L314">:314</a> _run     = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc:143</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L118">:118</a> _run = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L173">:173</a> _run = e.run();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc:165</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L204">:204</a> _run = e.run();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc:135</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L159">:159</a> _run = e.run();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:145</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L214">:214</a> _run = e.run();</td></tr>
<tr><td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:133</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L155">:155</a> _run = e.run();</td></tr>
<tr><td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc:322</td>
<td></td>
<td></td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc:114</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L148">:148</a> _run = e.run();</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:117</td>
<td></td>
<td></td></tr>
<tr><td>run/i</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L785">:785</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L347">:347</a> _run = e.run();</td></tr>
<tr><td rowspan=3>score/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L117">:117</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L246">:246</a> _score = _flashmatchTool-&gt;ClassifyTrack(e, spacepoint_ptr_v, hit_ptr_v, _peSpectrum, _peHypothesis);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L251">:251</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_acpt = _acpt; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L256">:256</a> _acpt_score = _score;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc:106</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L216">:216</a> _score = _flashmatchTool-&gt;ClassifySlice(e, pfp_ptr_v, spacepoint_v_v, hit_v_v, _peSpectrum, _peHypothesis);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L217">:217</a> if (_score &lt;= 0) continue;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L220">:220</a> _best_score = _score;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:120</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L260">:260</a> _score = _flashmatchTool-&gt;ClassifyTrack(e, spacepoint_ptr_v, hit_ptr_v, _peSpectrum, _peHypothesis);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L285">:285</a> if ( (_score &lt; _best_score) &amp;&amp; (_score &gt; 0) ) { _best_score = _score; _best_mucs = _mucs; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L291">:291</a> _mucs_score = _score;</td></tr>
<tr><td>score_acpt_idx/I</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L132">:132</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L255">:255</a> _score_acpt_idx = _score_v.size()-1;</td></tr>
<tr><td>score_mucs_idx/I</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L139">:139</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L288">:288</a> _score_mucs_idx = _score_v.size()-1;</td></tr>
<tr><td>secondshower_U_charge/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L278">:278</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L246">:246</a> _secondshower_U_charge  = charge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L305">:305</a> _secondshower_U_charge  = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_U_dir/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L283">:283</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L251">:251</a> _secondshower_U_dir     = angle;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L310">:310</a> _secondshower_U_dir     = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_U_dot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L282">:282</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L250">:250</a> _secondshower_U_dot     = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L309">:309</a> _secondshower_U_dot     = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_U_eigenratio/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L281">:281</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L249">:249</a> _secondshower_U_eigenratio = eigenVal(1) / eigenVal(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L308">:308</a> _secondshower_U_eigenratio  = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_U_nhit/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L279">:279</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L247">:247</a> _secondshower_U_nhit    = mosthits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L306">:306</a> _secondshower_U_nhit    = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>secondshower_U_vtxdist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L280">:280</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L248">:248</a> _secondshower_U_vtxdist = vtxdistancemin;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L307">:307</a> _secondshower_U_vtxdist = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td>secondshower_V_charge/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L285">:285</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L254">:254</a> _secondshower_V_charge  = charge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L312">:312</a> _secondshower_V_charge  = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_V_dir/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L290">:290</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L259">:259</a> _secondshower_V_dir     = angle;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L317">:317</a> _secondshower_V_dir     = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_V_dot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L289">:289</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L258">:258</a> _secondshower_V_dot     = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L316">:316</a> _secondshower_V_dot     = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_V_eigenratio/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L288">:288</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L257">:257</a> _secondshower_V_eigenratio = eigenVal(1) / eigenVal(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L315">:315</a> _secondshower_V_eigenratio  = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_V_nhit/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L286">:286</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L255">:255</a> _secondshower_V_nhit    = mosthits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L313">:313</a> _secondshower_V_nhit    = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>secondshower_V_vtxdist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L287">:287</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L256">:256</a> _secondshower_V_vtxdist = vtxdistancemin;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L314">:314</a> _secondshower_V_vtxdist = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td>secondshower_Y_charge/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L292">:292</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L262">:262</a> _secondshower_Y_charge  = charge;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L319">:319</a> _secondshower_Y_charge  = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_Y_dir/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L297">:297</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L267">:267</a> _secondshower_Y_dir     = angle;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L324">:324</a> _secondshower_Y_dir     = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_Y_dot/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L296">:296</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L266">:266</a> _secondshower_Y_dot     = dot;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L323">:323</a> _secondshower_Y_dot     = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_Y_eigenratio/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L295">:295</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L265">:265</a> _secondshower_Y_eigenratio = eigenVal(1) / eigenVal(0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L322">:322</a> _secondshower_Y_eigenratio  = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>secondshower_Y_nhit/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L293">:293</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L263">:263</a> _secondshower_Y_nhit    = mosthits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L320">:320</a> _secondshower_Y_nhit    = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>secondshower_Y_vtxdist/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SecondShowerTagger_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L294">:294</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L264">:264</a> _secondshower_Y_vtxdist = vtxdistancemin;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SecondShowerTagger_tool.cc#L321">:321</a> _secondshower_Y_vtxdist = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td>selected/I</td>
<td>NeutrinoSelectionFilter</td>
<td>Selection/NeutrinoSelectionFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L168">:168</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L297">:297</a> _selected = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L400">:400</a> _selected = 0;</td></tr>
<tr><td>shr1shr2moliereavg/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1690">:1690</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L258">:258</a> float _shr1shr2moliereavg; /**&lt; avg of moliere angle, merging the two leading showers */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1567">:1567</a> _shr1shr2moliereavg = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr1shr2moliererms/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1691">:1691</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L259">:259</a> float _shr1shr2moliererms; /**&lt; rms of moliere angle, merging the two leading showers */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1568">:1568</a> _shr1shr2moliererms = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr1trk1moliereavg/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1692">:1692</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L260">:260</a> float _shr1trk1moliereavg; /**&lt; avg of moliere angle, merging the leading shower and track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1569">:1569</a> _shr1trk1moliereavg = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr1trk1moliererms/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1693">:1693</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L261">:261</a> float _shr1trk1moliererms; /**&lt; rms of moliere angle, merging the leading shower and track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1570">:1570</a> _shr1trk1moliererms = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr1trk2moliereavg/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1694">:1694</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L262">:262</a> float _shr1trk2moliereavg; /**&lt; avg of moliere angle, merging the leading shower and 2nd leading track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1571">:1571</a> _shr1trk2moliereavg = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr1trk2moliererms/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1695">:1695</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L263">:263</a> float _shr1trk2moliererms; /**&lt; rms of moliere angle, merging the leading shower and 2nd leading track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1572">:1572</a> _shr1trk2moliererms = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr2_pfp_id/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1631">:1631</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L187">:187</a> size_t _shr2_pfp_id; /**&lt; Index of the 2nd leading shower in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L671">:671</a> _shr2_pfp_id = _shr_pfp_id;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L684">:684</a> _shr2_pfp_id = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1401">:1401</a> _shr2_pfp_id = 0;</td></tr>
<tr><td>shr3_pfp_id/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1633">:1633</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L188">:188</a> size_t _shr3_pfp_id; /**&lt; Index of the 3rd leading shower in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L665">:665</a> _shr3_pfp_id = _shr2_pfp_id;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L678">:678</a> _shr3_pfp_id = _shr2_pfp_id;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L692">:692</a> _shr3_pfp_id  = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1403">:1403</a> _shr3_pfp_id = 0;</td></tr>
<tr><td>shrMCSAS_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L792">:792</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L716">:716</a> _shrMCSAS_2_5cm = DoMomASCalc(shrStartcloud_2_5cm, _shrvtx);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L721">:721</a> if(isnan(_shrMCSAS_2_5cm) || isinf(_shrMCSAS_2_5cm)) _shrMCSAS_2_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L872">:872</a> _shrStart_2_5cm = -1; _shrStartMCS_2_5cm = -1; _shrMCSAS_2_5cm = -9999;</td></tr>
<tr><td>shrMCSAS_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L777">:777</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L638">:638</a> _shrMCSAS_5cm = DoMomASCalc(shrStartcloud_5cm, _shrvtx);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L643">:643</a> if(isnan(_shrMCSAS_5cm) || isinf(_shrMCSAS_5cm)) _shrMCSAS_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L866">:866</a> _shrStart_5cm = -1; _shrStartMCS_5cm = -1; _shrMCSAS_5cm = -9999;</td></tr>
<tr><td>shrMCSMom/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L762">:762</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L494">:494</a> _shrMCSMom = DoMCSCalc(PFPcloud, _shrvtx, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L845">:845</a> _shrMCSMom = -1;</td></tr>
<tr><td>shrMCSMom1h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L763">:763</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L516">:516</a> _shrMCSMom1h = DoMCSCalc(PFPcloud1h, _shrvtx, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L847">:847</a> _shrMCSMom2h = -1; _shrMCSMom1h = -1;</td></tr>
<tr><td>shrMCSMom2h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L764">:764</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L512">:512</a> _shrMCSMom2h = DoMCSCalc(PFPcloud2h, _shrvtx, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L847">:847</a> _shrMCSMom2h = -1; _shrMCSMom1h = -1;</td></tr>
<tr><td>shrPCA1CAS/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L750">:750</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L519">:519</a> _shrPCA1CAS = shrPCAAS.AS1C; _shrPCA2CAS = shrPCAAS.AS2C; _shrPCA3CAS = shrPCAAS.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L846">:846</a> _shrPCA1CAS = -9999; _shrPCA2CAS = -9999; _shrPCA3CAS = -9999;</td></tr>
<tr><td>shrPCA1CAS_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L793">:793</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L718">:718</a> _shrPCA1CAS_2_5cm = PCAAS_2_5cm.AS1C; _shrPCA2CAS_2_5cm = PCAAS_2_5cm.AS2C; _shrPCA3CAS_2_5cm = PCAAS_2_5cm.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L722">:722</a> if(isnan(_shrPCA1CAS_2_5cm) || isinf(_shrPCA1CAS_2_5cm)) _shrPCA1CAS_2_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L873">:873</a> _shrPCA1CAS_2_5cm = -9999; _shrPCA2CAS_2_5cm = -9999; _shrPCA3CAS_2_5cm = -9999;</td></tr>
<tr><td>shrPCA1CAS_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L778">:778</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L640">:640</a> _shrPCA1CAS_5cm = PCAAS_5cm.AS1C; _shrPCA2CAS_5cm = PCAAS_5cm.AS2C; _shrPCA3CAS_5cm = PCAAS_5cm.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L644">:644</a> if(isnan(_shrPCA1CAS_5cm) || isinf(_shrPCA1CAS_5cm)) _shrPCA1CAS_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L867">:867</a> _shrPCA1CAS_5cm = -9999; _shrPCA2CAS_5cm = -9999; _shrPCA3CAS_5cm = -9999;</td></tr>
<tr><td>shrPCA2CAS/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L751">:751</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L519">:519</a> _shrPCA1CAS = shrPCAAS.AS1C; _shrPCA2CAS = shrPCAAS.AS2C; _shrPCA3CAS = shrPCAAS.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L846">:846</a> _shrPCA1CAS = -9999; _shrPCA2CAS = -9999; _shrPCA3CAS = -9999;</td></tr>
<tr><td>shrPCA2CAS_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L794">:794</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L718">:718</a> _shrPCA1CAS_2_5cm = PCAAS_2_5cm.AS1C; _shrPCA2CAS_2_5cm = PCAAS_2_5cm.AS2C; _shrPCA3CAS_2_5cm = PCAAS_2_5cm.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L723">:723</a> if(isnan(_shrPCA2CAS_2_5cm) || isinf(_shrPCA2CAS_2_5cm)) _shrPCA2CAS_2_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L873">:873</a> _shrPCA1CAS_2_5cm = -9999; _shrPCA2CAS_2_5cm = -9999; _shrPCA3CAS_2_5cm = -9999;</td></tr>
<tr><td>shrPCA2CAS_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L779">:779</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L640">:640</a> _shrPCA1CAS_5cm = PCAAS_5cm.AS1C; _shrPCA2CAS_5cm = PCAAS_5cm.AS2C; _shrPCA3CAS_5cm = PCAAS_5cm.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L645">:645</a> if(isnan(_shrPCA2CAS_5cm) || isinf(_shrPCA2CAS_5cm)) _shrPCA2CAS_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L867">:867</a> _shrPCA1CAS_5cm = -9999; _shrPCA2CAS_5cm = -9999; _shrPCA3CAS_5cm = -9999;</td></tr>
<tr><td>shrPCA3CAS/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L752">:752</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L519">:519</a> _shrPCA1CAS = shrPCAAS.AS1C; _shrPCA2CAS = shrPCAAS.AS2C; _shrPCA3CAS = shrPCAAS.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L846">:846</a> _shrPCA1CAS = -9999; _shrPCA2CAS = -9999; _shrPCA3CAS = -9999;</td></tr>
<tr><td>shrPCA3CAS_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L795">:795</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L718">:718</a> _shrPCA1CAS_2_5cm = PCAAS_2_5cm.AS1C; _shrPCA2CAS_2_5cm = PCAAS_2_5cm.AS2C; _shrPCA3CAS_2_5cm = PCAAS_2_5cm.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L724">:724</a> if(isnan(_shrPCA3CAS_2_5cm) || isinf(_shrPCA3CAS_2_5cm)) _shrPCA3CAS_2_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L873">:873</a> _shrPCA1CAS_2_5cm = -9999; _shrPCA2CAS_2_5cm = -9999; _shrPCA3CAS_2_5cm = -9999;</td></tr>
<tr><td>shrPCA3CAS_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L780">:780</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L640">:640</a> _shrPCA1CAS_5cm = PCAAS_5cm.AS1C; _shrPCA2CAS_5cm = PCAAS_5cm.AS2C; _shrPCA3CAS_5cm = PCAAS_5cm.AS3C;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L646">:646</a> if(isnan(_shrPCA3CAS_5cm) || isinf(_shrPCA3CAS_5cm)) _shrPCA3CAS_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L867">:867</a> _shrPCA1CAS_5cm = -9999; _shrPCA2CAS_5cm = -9999; _shrPCA3CAS_5cm = -9999;</td></tr>
<tr><td>shrPCALen/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L766">:766</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L525">:525</a> float PFPLen = PFP_PCAres.length; _shrPCALen = PFPLen;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L852">:852</a> _shrPCALen = -1; _n_shrSpcPts = -1;</td></tr>
<tr><td>shrPCA_1Ce/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L746">:746</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L523">:523</a> _shrPCA_1Ce = PFP_PCAres.eVals(0); _shrPCA_2Ce = PFP_PCAres.eVals(1); _shrPCA_3Ce = PFP_PCAres.eVals(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L844">:844</a> _shrPCA_1Ce = -1; _shrPCA_2Ce = -1; _shrPCA_3Ce = -1;</td></tr>
<tr><td>shrPCA_1Cr/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L742">:742</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L522">:522</a> _shrPCA_1Cr = shr_eRatios(0); _shrPCA_2Cr = shr_eRatios(1); _shrPCA_3Cr = shr_eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L843">:843</a> _shrPCA_1Cr = -1; _shrPCA_2Cr = -1; _shrPCA_3Cr = -1;</td></tr>
<tr><td>shrPCA_1Cr1h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L758">:758</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L758">:758</a> _tree-&gt;Branch(&quot;shrPCA_1Cr1h&quot;, &amp;_shrPCA_1Cr1h, &quot;shrPCA_1Cr1h/f&quot;);//new</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L515">:515</a> _shrPCA_1Cr1h = PFP_PCAres1h.eRatios(0); _shrPCA_2Cr1h = PFP_PCAres1h.eRatios(1); _shrPCA_3Cr1h = PFP_PCAres1h.eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L850">:850</a> _shrPCA_1Cr1h = -1; _shrPCA_2Cr1h = -1; _shrPCA_3Cr1h = -1;</td></tr>
<tr><td>shrPCA_1Cr2h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L754">:754</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L754">:754</a> _tree-&gt;Branch(&quot;shrPCA_1Cr2h&quot;, &amp;_shrPCA_1Cr2h, &quot;shrPCA_1Cr2h/f&quot;);//new</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L511">:511</a> _shrPCA_1Cr2h = PFP_PCAres2h.eRatios(0); _shrPCA_2Cr2h = PFP_PCAres2h.eRatios(1); _shrPCA_3Cr2h = PFP_PCAres2h.eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L849">:849</a> _shrPCA_1Cr2h = -1; _shrPCA_2Cr2h = -1; _shrPCA_3Cr2h = -1;</td></tr>
<tr><td>shrPCA_2Ce/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L747">:747</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L523">:523</a> _shrPCA_1Ce = PFP_PCAres.eVals(0); _shrPCA_2Ce = PFP_PCAres.eVals(1); _shrPCA_3Ce = PFP_PCAres.eVals(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L844">:844</a> _shrPCA_1Ce = -1; _shrPCA_2Ce = -1; _shrPCA_3Ce = -1;</td></tr>
<tr><td>shrPCA_2Cr/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L743">:743</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L522">:522</a> _shrPCA_1Cr = shr_eRatios(0); _shrPCA_2Cr = shr_eRatios(1); _shrPCA_3Cr = shr_eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L843">:843</a> _shrPCA_1Cr = -1; _shrPCA_2Cr = -1; _shrPCA_3Cr = -1;</td></tr>
<tr><td>shrPCA_2Cr1h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L759">:759</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L759">:759</a> _tree-&gt;Branch(&quot;shrPCA_2Cr1h&quot;, &amp;_shrPCA_2Cr1h, &quot;shrPCA_2Cr1h/f&quot;);//new</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L515">:515</a> _shrPCA_1Cr1h = PFP_PCAres1h.eRatios(0); _shrPCA_2Cr1h = PFP_PCAres1h.eRatios(1); _shrPCA_3Cr1h = PFP_PCAres1h.eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L850">:850</a> _shrPCA_1Cr1h = -1; _shrPCA_2Cr1h = -1; _shrPCA_3Cr1h = -1;</td></tr>
<tr><td>shrPCA_2Cr2h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L755">:755</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L755">:755</a> _tree-&gt;Branch(&quot;shrPCA_2Cr2h&quot;, &amp;_shrPCA_2Cr2h, &quot;shrPCA_2Cr2h/f&quot;);//new</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L511">:511</a> _shrPCA_1Cr2h = PFP_PCAres2h.eRatios(0); _shrPCA_2Cr2h = PFP_PCAres2h.eRatios(1); _shrPCA_3Cr2h = PFP_PCAres2h.eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L849">:849</a> _shrPCA_1Cr2h = -1; _shrPCA_2Cr2h = -1; _shrPCA_3Cr2h = -1;</td></tr>
<tr><td>shrPCA_3Ce/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L748">:748</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L523">:523</a> _shrPCA_1Ce = PFP_PCAres.eVals(0); _shrPCA_2Ce = PFP_PCAres.eVals(1); _shrPCA_3Ce = PFP_PCAres.eVals(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L844">:844</a> _shrPCA_1Ce = -1; _shrPCA_2Ce = -1; _shrPCA_3Ce = -1;</td></tr>
<tr><td>shrPCA_3Cr/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L744">:744</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L522">:522</a> _shrPCA_1Cr = shr_eRatios(0); _shrPCA_2Cr = shr_eRatios(1); _shrPCA_3Cr = shr_eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L843">:843</a> _shrPCA_1Cr = -1; _shrPCA_2Cr = -1; _shrPCA_3Cr = -1;</td></tr>
<tr><td>shrPCA_3Cr1h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L760">:760</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L760">:760</a> _tree-&gt;Branch(&quot;shrPCA_3Cr1h&quot;, &amp;_shrPCA_3Cr1h, &quot;shrPCA_3Cr1h/f&quot;);//new</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L515">:515</a> _shrPCA_1Cr1h = PFP_PCAres1h.eRatios(0); _shrPCA_2Cr1h = PFP_PCAres1h.eRatios(1); _shrPCA_3Cr1h = PFP_PCAres1h.eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L850">:850</a> _shrPCA_1Cr1h = -1; _shrPCA_2Cr1h = -1; _shrPCA_3Cr1h = -1;</td></tr>
<tr><td>shrPCA_3Cr2h/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L756">:756</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L756">:756</a> _tree-&gt;Branch(&quot;shrPCA_3Cr2h&quot;, &amp;_shrPCA_3Cr2h, &quot;shrPCA_3Cr2h/f&quot;);//new</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L511">:511</a> _shrPCA_1Cr2h = PFP_PCAres2h.eRatios(0); _shrPCA_2Cr2h = PFP_PCAres2h.eRatios(1); _shrPCA_3Cr2h = PFP_PCAres2h.eRatios(2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L849">:849</a> _shrPCA_1Cr2h = -1; _shrPCA_2Cr2h = -1; _shrPCA_3Cr2h = -1;</td></tr>
<tr><td>shrStartMCS_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L791">:791</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L713">:713</a> _shrStartMCS_2_5cm = DoMCSCalc(shrStartcloud_2_5cm, _shrvtx, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L720">:720</a> if(isnan(_shrStartMCS_2_5cm) || isinf(_shrStartMCS_2_5cm)) _shrStartMCS_2_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L872">:872</a> _shrStart_2_5cm = -1; _shrStartMCS_2_5cm = -1; _shrMCSAS_2_5cm = -9999;</td></tr>
<tr><td>shrStartMCS_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L776">:776</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L635">:635</a> _shrStartMCS_5cm = DoMCSCalc(shrStartcloud_5cm, _shrvtx, PFPcentroid);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L642">:642</a> if(isnan(_shrStartMCS_5cm) || isinf(_shrStartMCS_5cm)) _shrStartMCS_5cm = -9999;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L866">:866</a> _shrStart_5cm = -1; _shrStartMCS_5cm = -1; _shrMCSAS_5cm = -9999;</td></tr>
<tr><td>shrStart_2_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L790">:790</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L699">:699</a> _shrStart_2_5cm = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L702">:702</a> _shrStart_2_5cm = _PCAWin_dist_2_5cm[i];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L872">:872</a> _shrStart_2_5cm = -1; _shrStartMCS_2_5cm = -1; _shrMCSAS_2_5cm = -9999;</td></tr>
<tr><td>shrStart_5cm/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L775">:775</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L620">:620</a> _shrStart_5cm = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L623">:623</a> _shrStart_5cm = _PCAWin_dist_5cm[i];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L627">:627</a> //cout &lt;&lt; &quot;IVAN: evt.sub.evt: &quot;&lt;&lt; e.run() &lt;&lt; &quot;.&quot; &lt;&lt; e.subRun() &lt;&lt; &quot;.&quot; &lt;&lt; e.event() &lt;&lt; &quot;, _shrStart_5cm chosen = &quot; &lt;&lt; _shrStart_5cm &lt;&lt; endl;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L866">:866</a> _shrStart_5cm = -1; _shrStartMCS_5cm = -1; _shrMCSAS_5cm = -9999;</td></tr>
<tr><td rowspan=2>shr_bkt_E/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1740">:1740</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L239">:239</a> float _shr_bkt_E;            /**&lt; Energy of the MCParticle matched to the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L715">:715</a> _shr_bkt_E = E;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1513">:1513</a> _shr_bkt_E = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:975</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L190">:190</a> float _shr_bkt_E; /**&lt; Energy of the MCParticle matched to the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L502">:502</a> _shr_bkt_E = E;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L887">:887</a> _shr_bkt_E = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bkt_completeness/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1739">:1739</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L238">:238</a> float _shr_bkt_completeness; /**&lt; Completeness of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L714">:714</a> _shr_bkt_completeness = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1512">:1512</a> _shr_bkt_completeness = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:974</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L189">:189</a> float _shr_bkt_completeness; /**&lt; Completeness of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L501">:501</a> _shr_bkt_completeness = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L886">:886</a> _shr_bkt_completeness = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bkt_pdg/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1737">:1737</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L240">:240</a> int _shr_bkt_pdg;            /**&lt; PDG code of the MCParticle matched to the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L712">:712</a> _shr_bkt_pdg = PDG;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1510">:1510</a> _shr_bkt_pdg = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:972</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L191">:191</a> int _shr_bkt_pdg; /**&lt; PDG code of the MCParticle matched to the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L499">:499</a> _shr_bkt_pdg = PDG;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L884">:884</a> _shr_bkt_pdg = 0;</td></tr>
<tr><td rowspan=2>shr_bkt_purity/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1738">:1738</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L237">:237</a> float _shr_bkt_purity;       /**&lt; Purity of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L713">:713</a> _shr_bkt_purity = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1511">:1511</a> _shr_bkt_purity = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:973</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L188">:188</a> float _shr_bkt_purity; /**&lt; Purity of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L500">:500</a> _shr_bkt_purity = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L885">:885</a> _shr_bkt_purity = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bragg_kaon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1730">:1730</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L184">:184</a> float _shr_bragg_kaon;             /**&lt; Kaon Bragg likelihood for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1040">:1040</a> _shr_bragg_kaon = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, kaon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1614">:1614</a> _shr_bragg_kaon = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:965</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L151">:151</a> float _shr_bragg_kaon; /**&lt; Kaon Bragg likelihood for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L629">:629</a> _shr_bragg_kaon = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, kaon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L910">:910</a> _shr_bragg_kaon = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bragg_mip/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1729">:1729</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L182">:182</a> float _shr_bragg_mip;              /**&lt; MIP Bragg likelihood score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1042">:1042</a> _shr_bragg_mip = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1612">:1612</a> _shr_bragg_mip = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:964</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L149">:149</a> float _shr_bragg_mip; /**&lt; MIP Bragg likelihood score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L631">:631</a> _shr_bragg_mip = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L908">:908</a> _shr_bragg_mip = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bragg_mu/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1728">:1728</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L181">:181</a> float _shr_bragg_mu;               /**&lt; Muon Bragg likelihood score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1036">:1036</a> _shr_bragg_mu = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, muon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1611">:1611</a> _shr_bragg_mu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:963</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L148">:148</a> float _shr_bragg_mu; /**&lt; Muon Bragg likelihood score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L625">:625</a> _shr_bragg_mu = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, muon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L907">:907</a> _shr_bragg_mu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bragg_p/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1727">:1727</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L180">:180</a> float _shr_bragg_p;                /**&lt; Proton Bragg likelihood score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1034">:1034</a> _shr_bragg_p = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, proton-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1610">:1610</a> _shr_bragg_p = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:962</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L147">:147</a> float _shr_bragg_p; /**&lt; Proton Bragg likelihood score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L623">:623</a> _shr_bragg_p = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, proton-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L906">:906</a> _shr_bragg_p = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_bragg_pion/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1731">:1731</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L183">:183</a> float _shr_bragg_pion;             /**&lt; Pion Bragg likelihood for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1038">:1038</a> _shr_bragg_pion = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, pion-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1613">:1613</a> _shr_bragg_pion = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:966</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L150">:150</a> float _shr_bragg_pion; /**&lt; Pion Bragg likelihood for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L627">:627</a> _shr_bragg_pion = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, pion-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L909">:909</a> _shr_bragg_pion = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_chimu/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1726">:1726</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L179">:179</a> float _shr_pidchimu;               /**&lt; Chi2 muon score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1033">:1033</a> _shr_pidchimu = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, muon-&gt;PdgCode(), 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1609">:1609</a> _shr_pidchimu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:961</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L146">:146</a> float _shr_pidchimu; /**&lt; Chi2 muon score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L622">:622</a> _shr_pidchimu = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, muon-&gt;PdgCode(), 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L905">:905</a> _shr_pidchimu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_chipr/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1725">:1725</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L178">:178</a> float _shr_pidchipr;               /**&lt; Chi2 proton score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1032">:1032</a> _shr_pidchipr = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, proton-&gt;PdgCode(), 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1608">:1608</a> _shr_pidchipr = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:960</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L145">:145</a> float _shr_pidchipr; /**&lt; Chi2 proton score for the leading shower (with the shower reconstructed as track) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L621">:621</a> _shr_pidchipr = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, proton-&gt;PdgCode(), 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L904">:904</a> _shr_pidchipr = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_daughters/i</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L828">:828</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L174">:174</a> uint _shr_daughters; // number of shower daughters</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L616">:616</a> _shr_daughters = this_num_shr_d;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L667">:667</a> _shr_daughters = std::numeric_limits&lt;uint&gt;::lowest();</td></tr>
<tr><td rowspan=3>shr_dedx_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1663">:1663</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L160">:160</a> float _shr_dedx_U;                 /**&lt; dE/dx of the leading shower on the U plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L742">:742</a> _shr_dedx_U = shr-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1415">:1415</a> _shr_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:950</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L127">:127</a> float _shr_dedx_U; /**&lt; dE/dx of the leading shower on the U plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L526">:526</a> _shr_dedx_U = shr-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L814">:814</a> _shr_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:361</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L88">:88</a> float _shr_dedx_Y, _shr_dedx_V, _shr_dedx_U;             // shower dEdx</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L226">:226</a> _shr_dedx_U = shr-&gt;dEdx()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L385">:385</a> _shr_dedx_U = 0;</td></tr>
<tr><td rowspan=2>shr_dedx_U_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1666">:1666</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L163">:163</a> float _shr_dedx_U_cali;            /**&lt; Calibrated dE/dx of the leading shower on the U plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L745">:745</a> _shr_dedx_U_cali = shr-&gt;dEdx()[0] * dqdx_cali[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1418">:1418</a> _shr_dedx_U_cali = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:953</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L130">:130</a> float _shr_dedx_U_cali; /**&lt; Calibrated dE/dx of the leading shower on the U plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L529">:529</a> _shr_dedx_U_cali = shr-&gt;dEdx()[0] * dqdx_cali[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L817">:817</a> _shr_dedx_U_cali = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=3>shr_dedx_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1662">:1662</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L159">:159</a> float _shr_dedx_V;                 /**&lt; dE/dx of the leading shower on the V plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L741">:741</a> _shr_dedx_V = shr-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1414">:1414</a> _shr_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:949</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L126">:126</a> float _shr_dedx_V; /**&lt; dE/dx of the leading shower on the V plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L525">:525</a> _shr_dedx_V = shr-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L813">:813</a> _shr_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:358</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L88">:88</a> float _shr_dedx_Y, _shr_dedx_V, _shr_dedx_U;             // shower dEdx</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L224">:224</a> _shr_dedx_V = shr-&gt;dEdx()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L383">:383</a> _shr_dedx_V = 0;</td></tr>
<tr><td rowspan=2>shr_dedx_V_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1665">:1665</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L162">:162</a> float _shr_dedx_V_cali;            /**&lt; Calibrated dE/dx of the leading shower on the V plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L744">:744</a> _shr_dedx_V_cali = shr-&gt;dEdx()[1] * dqdx_cali[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1417">:1417</a> _shr_dedx_V_cali = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:952</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L129">:129</a> float _shr_dedx_V_cali; /**&lt; Calibrated dE/dx of the leading shower on the V plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L528">:528</a> _shr_dedx_V_cali = shr-&gt;dEdx()[1] * dqdx_cali[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L816">:816</a> _shr_dedx_V_cali = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=3>shr_dedx_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1661">:1661</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L158">:158</a> float _shr_dedx_Y;                 /**&lt; dE/dx of the leading shower on the Y plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L740">:740</a> _shr_dedx_Y = shr-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1413">:1413</a> _shr_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:948</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L125">:125</a> float _shr_dedx_Y; /**&lt; dE/dx of the leading shower on the Y plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L524">:524</a> _shr_dedx_Y = shr-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L812">:812</a> _shr_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:355</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L88">:88</a> float _shr_dedx_Y, _shr_dedx_V, _shr_dedx_U;             // shower dEdx</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L222">:222</a> _shr_dedx_Y = shr-&gt;dEdx()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L381">:381</a> _shr_dedx_Y = 0;</td></tr>
<tr><td rowspan=2>shr_dedx_Y_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1664">:1664</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L161">:161</a> float _shr_dedx_Y_cali;            /**&lt; Calibrated dE/dx of the leading shower on the Y plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L743">:743</a> _shr_dedx_Y_cali = shr-&gt;dEdx()[2] * dqdx_cali[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1416">:1416</a> _shr_dedx_Y_cali = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:951</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L128">:128</a> float _shr_dedx_Y_cali; /**&lt; Calibrated dE/dx of the leading shower on the Y plane with the 1x4 cm box method */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L527">:527</a> _shr_dedx_Y_cali = shr-&gt;dEdx()[2] * dqdx_cali[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L815">:815</a> _shr_dedx_Y_cali = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_dedx_fit_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L362">:362</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L89">:89</a> float _shr_dedx_fit_Y, _shr_dedx_fit_V, _shr_dedx_fit_U; // shower dEdx from track-fitter</td>
<td></td></tr>
<tr><td>shr_dedx_fit_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L359">:359</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L89">:89</a> float _shr_dedx_fit_Y, _shr_dedx_fit_V, _shr_dedx_fit_U; // shower dEdx from track-fitter</td>
<td></td></tr>
<tr><td>shr_dedx_fit_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L356">:356</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L89">:89</a> float _shr_dedx_fit_Y, _shr_dedx_fit_V, _shr_dedx_fit_U; // shower dEdx from track-fitter</td>
<td></td></tr>
<tr><td>shr_dedx_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L539">:539</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_dedx_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L540">:540</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_dedx_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L541">:541</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_dist/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L363">:363</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L90">:90</a> float _shr_dist;                                         // shower start point distance to vertex</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L233">:233</a> _shr_dist = (shr-&gt;ShowerStart() - nuvtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L386">:386</a> _shr_dist = -1;</td></tr>
<tr><td>shr_dist_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L552">:552</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_distance/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1735">:1735</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L164">:164</a> float _shr_distance;               /**&lt; Distance between leading shower vertex and reconstructed neutrino vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L731">:731</a> _shr_distance = (shr-&gt;ShowerStart() - nuvtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1428">:1428</a> _shr_distance = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:970</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L131">:131</a> float _shr_distance; /**&lt; Distance between leading shower vertex and reconstructed neutrino vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L516">:516</a> _shr_distance = (shr-&gt;ShowerStart() - nuvtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L823">:823</a> _shr_distance = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_energy/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1636">:1636</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L150">:150</a> float _shr_energy;                 /**&lt; Energy of the shower with the largest number of hits (in GeV) */<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L750">:750</a> _shr_energy = shr-&gt;Energy()[2] / 1000; // GeV</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L672">:672</a> _shr_energy_second = _shr_energy;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L750">:750</a> _shr_energy = shr-&gt;Energy()[2] / 1000; // GeV<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L751">:751</a> _shr_energy_cali = _shr_energy * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1420">:1420</a> _shr_energy = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:927</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L121">:121</a> float _shr_energy; /**&lt; Energy of the shower with the largest number of hits (in GeV) */<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L534">:534</a> _shr_energy = shr-&gt;Energy()[2] / 1000; // GeV</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L534">:534</a> _shr_energy = shr-&gt;Energy()[2] / 1000; // GeV<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L535">:535</a> _shr_energy_cali = _shr_energy * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L819">:819</a> _shr_energy = 0;</td></tr>
<tr><td>shr_energy_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L360">:360</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L87">:87</a> float _shr_energy_Y, _shr_energy_V, _shr_energy_U;       // shower energy</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L225">:225</a> _shr_energy_U = shr-&gt;Energy()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L384">:384</a> _shr_energy_U = 0;</td></tr>
<tr><td>shr_energy_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L357">:357</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L87">:87</a> float _shr_energy_Y, _shr_energy_V, _shr_energy_U;       // shower energy</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L223">:223</a> _shr_energy_V = shr-&gt;Energy()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L382">:382</a> _shr_energy_V = 0;</td></tr>
<tr><td>shr_energy_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L354">:354</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L87">:87</a> float _shr_energy_Y, _shr_energy_V, _shr_energy_U;       // shower energy</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L221">:221</a> _shr_energy_Y = shr-&gt;Energy()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L380">:380</a> _shr_energy_Y = 0;</td></tr>
<tr><td rowspan=2>shr_energy_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1640">:1640</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L154">:154</a> float _shr_energy_cali;            /**&lt; Energy of the calibrated shower with the largest number of hits (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L751">:751</a> _shr_energy_cali = _shr_energy * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1423">:1423</a> _shr_energy_cali = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:929</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L123">:123</a> float _shr_energy_cali; /**&lt; Energy of the calibrated shower with the largest number of hits (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L535">:535</a> _shr_energy_cali = _shr_energy * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L820">:820</a> _shr_energy_cali = 0;</td></tr>
<tr><td>shr_energy_second/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1637">:1637</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L151">:151</a> float _shr_energy_second;          /**&lt; Energy of the shower with the second largest number of hits (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L672">:672</a> _shr_energy_second = _shr_energy;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L685">:685</a> _shr_energy_second = shr-&gt;Energy()[2] / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1421">:1421</a> _shr_energy_second = 0;</td></tr>
<tr><td>shr_energy_second_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1641">:1641</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L673">:673</a> _shr_energy_second_cali = _shr_energy_cali;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L686">:686</a> _shr_energy_second_cali = shr-&gt;Energy()[2] / 1000 * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1424">:1424</a> _shr_energy_second_cali = 0;</td></tr>
<tr><td>shr_energy_third/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1638">:1638</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L667">:667</a> _shr_energy_third = _shr_energy_second;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L680">:680</a> _shr_energy_third = _shr_energy_second;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L693">:693</a> _shr_energy_third = shr-&gt;Energy()[2] / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1422">:1422</a> _shr_energy_third = 0;</td></tr>
<tr><td>shr_energy_third_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1642">:1642</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L668">:668</a> _shr_energy_third_cali = _shr_energy_second_cali;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L681">:681</a> _shr_energy_third_cali = _shr_energy_second_cali;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L694">:694</a> _shr_energy_third_cali = shr-&gt;Energy()[2] / 1000 * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1425">:1425</a> _shr_energy_third_cali = 0;</td></tr>
<tr><td rowspan=2>shr_energy_tot/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1635">:1635</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L153">:153</a> float _shr_energy_tot;             /**&lt; Sum of the energy of the showers (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L648">:648</a> _shr_energy_tot += shr-&gt;Energy()[2] / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1427">:1427</a> _shr_energy_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:926</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L122">:122</a> float _shr_energy_tot; /**&lt; Sum of the energy of the showers (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L478">:478</a> _shr_energy_tot += shr-&gt;Energy()[2] / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L822">:822</a> _shr_energy_tot = 0;</td></tr>
<tr><td rowspan=2>shr_energy_tot_cali/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1639">:1639</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L157">:157</a> float _shr_energy_tot_cali;        /**&lt; Sum of the energy of the calibrated showers (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L653">:653</a> _shr_energy_tot_cali += shr-&gt;Energy()[2] / 1000 * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1426">:1426</a> _shr_energy_tot_cali = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:928</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L124">:124</a> float _shr_energy_tot_cali; /**&lt; Sum of the energy of the calibrated showers (in GeV) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L483">:483</a> _shr_energy_tot_cali += shr-&gt;Energy()[2] / 1000 * cali_corr[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L821">:821</a> _shr_energy_tot_cali = 0;</td></tr>
<tr><td>shr_energy_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L543">:543</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_energy_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L544">:544</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_energy_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L545">:545</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_hits_2nd/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1781">:1781</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L137">:137</a> unsigned int _shr_hits_2nd;        /**&lt; Number of hits of the 2nd leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L670">:670</a> _shr_hits_2nd = _shr_hits_max;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L683">:683</a> _shr_hits_2nd = shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1409">:1409</a> _shr_hits_2nd = 0;</td></tr>
<tr><td>shr_hits_3rd/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1783">:1783</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L138">:138</a> unsigned int _shr_hits_3rd;        /**&lt; Number of hits of the 3rd leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L666">:666</a> _shr_hits_3rd = _shr_hits_2nd;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L679">:679</a> _shr_hits_3rd = _shr_hits_2nd;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L691">:691</a> _shr_hits_3rd = shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1411">:1411</a> _shr_hits_3rd = 0;</td></tr>
<tr><td rowspan=3>shr_hits_max/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1773">:1773</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L136">:136</a> unsigned int _shr_hits_max;        /**&lt; Number of hits of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L754">:754</a> _shr_hits_max = shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1407">:1407</a> _shr_hits_max = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc:1779</td>
<td></td>
<td></td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1005</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L111">:111</a> unsigned int _shr_hits_max; /**&lt; Number of hits of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L538">:538</a> _shr_hits_max = shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L810">:810</a> _shr_hits_max = 0;</td></tr>
<tr><td>shr_hits_max_MCStool/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L737">:737</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L202">:202</a> unsigned int _shr_hits_max;        /**&lt; Number of hits of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L415">:415</a> _shr_hits_max = shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L839">:839</a> _shr_pfp_id = 0; _shr_hits_max = 0; _n_showers_contained = 0;  _hits_outfv = 0;</td></tr>
<tr><td>shr_hits_start_U_wire_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L292">:292</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L249">:249</a> _shr_hits_start_U_wire_v.back() = wire_coord_hit_min;</td></tr>
<tr><td>shr_hits_start_U_x_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L293">:293</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L250">:250</a> _shr_hits_start_U_x_v.back() = x_hit_min;</td></tr>
<tr><td>shr_hits_start_V_wire_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L294">:294</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L254">:254</a> _shr_hits_start_V_wire_v.back() = wire_coord_hit_min;</td></tr>
<tr><td>shr_hits_start_V_x_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L295">:295</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L255">:255</a> _shr_hits_start_V_x_v.back() = x_hit_min;</td></tr>
<tr><td>shr_hits_start_Y_wire_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L296">:296</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L259">:259</a> _shr_hits_start_Y_wire_v.back() = wire_coord_hit_min;</td></tr>
<tr><td>shr_hits_start_Y_x_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L297">:297</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L260">:260</a> _shr_hits_start_Y_x_v.back() = x_hit_min;</td></tr>
<tr><td rowspan=2>shr_hits_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1812">:1812</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L142">:142</a> unsigned int _shr_hits_tot;        /**&lt; Total number of shower hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L655">:655</a> _shr_hits_tot += shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1453">:1453</a> _shr_hits_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1011</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L113">:113</a> unsigned int _shr_hits_tot; /**&lt; Total number of shower hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L485">:485</a> _shr_hits_tot += shr_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L842">:842</a> _shr_hits_tot = 0;</td></tr>
<tr><td rowspan=2>shr_hits_u_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1814">:1814</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L149">:149</a> unsigned int _shr_hits_u_tot;      /**&lt; Total number of shower hits on the U plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L627">:627</a> _shr_hits_u_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1456">:1456</a> _shr_hits_u_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1013</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L120">:120</a> unsigned int _shr_hits_u_tot; /**&lt; Total number of shower hits on the U plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L466">:466</a> _shr_hits_u_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L845">:845</a> _shr_hits_u_tot = 0;</td></tr>
<tr><td rowspan=2>shr_hits_v_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1815">:1815</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L148">:148</a> unsigned int _shr_hits_v_tot;      /**&lt; Total number of shower hits on the V plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L634">:634</a> _shr_hits_v_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1455">:1455</a> _shr_hits_v_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1014</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L119">:119</a> unsigned int _shr_hits_v_tot; /**&lt; Total number of shower hits on the V plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L470">:470</a> _shr_hits_v_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L844">:844</a> _shr_hits_v_tot = 0;</td></tr>
<tr><td rowspan=2>shr_hits_y_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1813">:1813</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L147">:147</a> unsigned int _shr_hits_y_tot;      /**&lt; Total number of shower hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L641">:641</a> _shr_hits_y_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1454">:1454</a> _shr_hits_y_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1012</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L118">:118</a> unsigned int _shr_hits_y_tot; /**&lt; Total number of shower hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L474">:474</a> _shr_hits_y_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L843">:843</a> _shr_hits_y_tot = 0;</td></tr>
<tr><td>shr_llr_pid_score_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L600">:600</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L531">:531</a> _shr_llr_pid_score_v.back() = atan(_shr_llr_pid_v.back() / 10.) * 2 / 3.14159266;</td></tr>
<tr><td>shr_llr_pid_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L596">:596</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L519">:519</a> _shr_llr_pid_u_v.back() = llr_pid;</td></tr>
<tr><td>shr_llr_pid_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L599">:599</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L529">:529</a> _shr_llr_pid_v.back() += llr_pid;</td></tr>
<tr><td>shr_llr_pid_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L597">:597</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L523">:523</a> _shr_llr_pid_v_v.back() = llr_pid;</td></tr>
<tr><td>shr_llr_pid_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L598">:598</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L527">:527</a> _shr_llr_pid_y_v.back() = llr_pid;</td></tr>
<tr><td>shr_llrpid_dedx/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1677">:1677</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L314">:314</a> float _shr_llrpid_dedx;   /**&lt; dE/dx of the leading shower (all three planes) with LLR PID */<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L891">:891</a> _shr_llrpid_dedx = 0.; // reset dE/dx for shower to 0</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L837">:837</a> _shr_llrpid_dedx   = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L891">:891</a> _shr_llrpid_dedx = 0.; // reset dE/dx for shower to 0<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L966">:966</a> _shr_llrpid_dedx += llr_pid_shr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1014">:1014</a> _shr_llrpid_dedx = atan(_shr_llrpid_dedx / 100.) * 2 / 3.14159266;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1592">:1592</a> _shr_llrpid_dedx   = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_llrpid_dedx_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1676">:1676</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L313">:313</a> float _shr_llrpid_dedx_U; /**&lt; dE/dx of the leading shower on the Y plane with the LLR PID */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L836">:836</a> _shr_llrpid_dedx_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L894">:894</a> _shr_llrpid_dedx_U = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1000">:1000</a> _shr_llrpid_dedx_U = llr_pid_shr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1591">:1591</a> _shr_llrpid_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_llrpid_dedx_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1675">:1675</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L312">:312</a> float _shr_llrpid_dedx_V; /**&lt; dE/dx of the leading shower on the Y plane with the LLR PID */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L835">:835</a> _shr_llrpid_dedx_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L893">:893</a> _shr_llrpid_dedx_V = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L985">:985</a> _shr_llrpid_dedx_V = llr_pid_shr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1590">:1590</a> _shr_llrpid_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_llrpid_dedx_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1674">:1674</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L311">:311</a> float _shr_llrpid_dedx_Y; /**&lt; dE/dx of the leading shower on the Y plane with the LLR PID */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L834">:834</a> _shr_llrpid_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L892">:892</a> _shr_llrpid_dedx_Y = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L970">:970</a> _shr_llrpid_dedx_Y = llr_pid_shr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1589">:1589</a> _shr_llrpid_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_maxe_pfp_i/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L370">:370</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L220">:220</a> _shr_maxe_pfp_i = i_pfp; // Index of the PFParticle corresponding to the most energetic shower</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L220">:220</a> _shr_maxe_pfp_i = i_pfp; // Index of the PFParticle corresponding to the most energetic shower<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L393">:393</a> _shr_maxe_pfp_i = 0;</td></tr>
<tr><td>shr_moliere_avg_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L602">:602</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_moliere_rms_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L603">:603</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_openangle/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1652">:1652</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L177">:177</a> float _shr_openangle;              /**&lt; Opening angle of the shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L761">:761</a> _shr_openangle = shr-&gt;OpenAngle();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1509">:1509</a> _shr_openangle = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:939</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L144">:144</a> float _shr_openangle; /**&lt; Opening angle of the shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L545">:545</a> _shr_openangle = shr-&gt;OpenAngle();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L883">:883</a> _shr_openangle = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_openangle_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L561">:561</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_pca_0/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1645">:1645</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L174">:174</a> float _shr_pca_0;                  /**&lt; First eigenvalue of the PCAxis of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L766">:766</a> _shr_pca_0 = pca_pxy_v[0]-&gt;getEigenValues()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1505">:1505</a> _shr_pca_0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:932</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L141">:141</a> float _shr_pca_0; /**&lt; First eigenvalue of the PCAxis of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L448">:448</a> _shr_pca_0 = pca_pxy_v[0]-&gt;getEigenValues()[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L879">:879</a> _shr_pca_0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_pca_1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1646">:1646</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L175">:175</a> float _shr_pca_1;                  /**&lt; Second eigenvalue of the PCAxis of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L767">:767</a> _shr_pca_1 = pca_pxy_v[0]-&gt;getEigenValues()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1506">:1506</a> _shr_pca_1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:933</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L142">:142</a> float _shr_pca_1; /**&lt; Second eigenvalue of the PCAxis of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L449">:449</a> _shr_pca_1 = pca_pxy_v[0]-&gt;getEigenValues()[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L880">:880</a> _shr_pca_1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_pca_2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1647">:1647</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L176">:176</a> float _shr_pca_2;                  /**&lt; Third eigenvalue of the PCAxis of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L768">:768</a> _shr_pca_2 = pca_pxy_v[0]-&gt;getEigenValues()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1507">:1507</a> _shr_pca_2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:934</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L143">:143</a> float _shr_pca_2; /**&lt; Third eigenvalue of the PCAxis of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L450">:450</a> _shr_pca_2 = pca_pxy_v[0]-&gt;getEigenValues()[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L881">:881</a> _shr_pca_2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=3>shr_pfp_id/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L736">:736</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L203">:203</a> size_t _shr_pfp_id; /**&lt; Index of the leading shower in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L414">:414</a> _shr_pfp_id = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L839">:839</a> _shr_pfp_id = 0; _shr_hits_max = 0; _n_showers_contained = 0;  _hits_outfv = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc:1629</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L186">:186</a> size_t _shr_pfp_id; /**&lt; Index of the leading shower in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L753">:753</a> _shr_pfp_id = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1399">:1399</a> _shr_pfp_id = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:924</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L153">:153</a> size_t _shr_pfp_id; /**&lt; Index of the leading shower in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L537">:537</a> _shr_pfp_id = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L806">:806</a> _shr_pfp_id = 0;</td></tr>
<tr><td>shr_pfp_id_v ("std::vector< size_t >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L547">:547</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_phi/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1644">:1644</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L170">:170</a> float _shr_phi;                    /**&lt; Reconstructed phi angle for the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L757">:757</a> _shr_phi = shr-&gt;Direction().Phi();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1501">:1501</a> _shr_phi = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:931</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L137">:137</a> float _shr_phi; /**&lt; Reconstructed phi angle for the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L541">:541</a> _shr_phi = shr-&gt;Direction().Phi();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L875">:875</a> _shr_phi = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_phi_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L563">:563</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_pitch_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L565">:565</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_pitch_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L566">:566</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_pitch_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L567">:567</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=3>shr_px/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1649">:1649</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L171">:171</a> float _shr_px;                     /**&lt; X component of the reconstructed momentum of the leading shower (in GeV/c) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L758">:758</a> _shr_px = shr_p.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1502">:1502</a> _shr_px = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:936</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L138">:138</a> float _shr_px; /**&lt; X component of the reconstructed momentum of the leading shower (in GeV/c) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L542">:542</a> _shr_px = shr_p.X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L876">:876</a> _shr_px = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:367</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L92">:92</a> float _shr_px, _shr_py, _shr_pz;                         // shower momentum vector</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L230">:230</a> _shr_px = shr-&gt;Direction().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L390">:390</a> _shr_px = 0;</td></tr>
<tr><td>shr_px_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L557">:557</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=3>shr_py/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1650">:1650</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L172">:172</a> float _shr_py;                     /**&lt; Y component of the reconstructed momentum of the leading shower (in GeV/c) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L759">:759</a> _shr_py = shr_p.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1503">:1503</a> _shr_py = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:937</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L139">:139</a> float _shr_py; /**&lt; Y component of the reconstructed momentum of the leading shower (in GeV/c) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L543">:543</a> _shr_py = shr_p.Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L877">:877</a> _shr_py = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:368</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L92">:92</a> float _shr_px, _shr_py, _shr_pz;                         // shower momentum vector</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L231">:231</a> _shr_py = shr-&gt;Direction().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L391">:391</a> _shr_py = 0;</td></tr>
<tr><td>shr_py_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L558">:558</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=3>shr_pz/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1651">:1651</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L173">:173</a> float _shr_pz;                     /**&lt; Z component of the reconstructed momentum of the leading shower (in GeV/c) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L760">:760</a> _shr_pz = shr_p.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1504">:1504</a> _shr_pz = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:938</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L140">:140</a> float _shr_pz; /**&lt; Z component of the reconstructed momentum of the leading shower (in GeV/c) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L544">:544</a> _shr_pz = shr_p.Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L878">:878</a> _shr_pz = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:369</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L92">:92</a> float _shr_px, _shr_py, _shr_pz;                         // shower momentum vector</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L232">:232</a> _shr_pz = shr-&gt;Direction().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L392">:392</a> _shr_pz = 0;</td></tr>
<tr><td>shr_pz_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L559">:559</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=3>shr_score/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1736">:1736</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L168">:168</a> float _shr_score;                  /**&lt; Pandora track score for the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L755">:755</a> _shr_score = trkshrscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1419">:1419</a> _shr_score = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:971</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L135">:135</a> float _shr_score; /**&lt; Pandora track score for the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L539">:539</a> _shr_score = trkshrscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L818">:818</a> _shr_score = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc:353</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L86">:86</a> float _shr_score;                                        // shower classification score (1 = track-like)</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L86">:86</a> float _shr_score;                                        // shower classification score (1 = track-like)<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L203">:203</a> _shr_score = trkshrscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L379">:379</a> _shr_score = -1;</td></tr>
<tr><td>shr_spacepoint_start_U_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L289">:289</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L212">:212</a> _shr_spacepoint_start_U_v.back() = searchingfornues::YZtoPlanecoordinate(_shr_spacepoint_start_y_v.back(), _shr_spacepoint_start_z_v.back(), 0);</td></tr>
<tr><td>shr_spacepoint_start_V_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L290">:290</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L213">:213</a> _shr_spacepoint_start_V_v.back() = searchingfornues::YZtoPlanecoordinate(_shr_spacepoint_start_y_v.back(), _shr_spacepoint_start_z_v.back(), 1);</td></tr>
<tr><td>shr_spacepoint_start_x_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L285">:285</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L208">:208</a> _shr_spacepoint_start_x_v.back() = spacepoints[index_smallest_distance]-&gt;XYZ()[0];</td></tr>
<tr><td>shr_spacepoint_start_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L286">:286</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L209">:209</a> _shr_spacepoint_start_y_v.back() = spacepoints[index_smallest_distance]-&gt;XYZ()[1];</td></tr>
<tr><td>shr_spacepoint_start_z_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerStartPoint_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L287">:287</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerStartPoint_tool.cc#L210">:210</a> _shr_spacepoint_start_z_v.back() = spacepoints[index_smallest_distance]-&gt;XYZ()[2];</td></tr>
<tr><td>shr_start_U_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L554">:554</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_start_V_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L555">:555</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_start_x/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1658">:1658</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L289">:289</a> float _shr_start_x;       /**&lt; Start x coordinate of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L746">:746</a> _shr_start_x = shr-&gt;ShowerStart().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1517">:1517</a> _shr_start_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:945</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L202">:202</a> float _shr_start_x; /**&lt; Start x coordinate of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L530">:530</a> _shr_start_x = shr-&gt;ShowerStart().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L891">:891</a> _shr_start_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_start_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L549">:549</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_start_y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1659">:1659</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L290">:290</a> float _shr_start_y;       /**&lt; Start y coordinate of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L747">:747</a> _shr_start_y = shr-&gt;ShowerStart().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1518">:1518</a> _shr_start_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:946</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L203">:203</a> float _shr_start_y; /**&lt; Start y coordinate of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L531">:531</a> _shr_start_y = shr-&gt;ShowerStart().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L892">:892</a> _shr_start_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_start_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L550">:550</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_start_z/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1660">:1660</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L291">:291</a> float _shr_start_z;       /**&lt; Start z coordinate of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L748">:748</a> _shr_start_z = shr-&gt;ShowerStart().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1519">:1519</a> _shr_start_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:947</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L204">:204</a> float _shr_start_z; /**&lt; Start z coordinate of the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L532">:532</a> _shr_start_z = shr-&gt;ShowerStart().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L893">:893</a> _shr_start_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_start_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L551">:551</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>shr_theta/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1643">:1643</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L169">:169</a> float _shr_theta;                  /**&lt; Reconstructed theta angle for the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L756">:756</a> _shr_theta = shr-&gt;Direction().Theta();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1500">:1500</a> _shr_theta = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:930</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L136">:136</a> float _shr_theta; /**&lt; Reconstructed theta angle for the leading shower */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L540">:540</a> _shr_theta = shr-&gt;Direction().Theta();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L874">:874</a> _shr_theta = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_theta_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L562">:562</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_tkfit_2cm_dedx_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1708">:1708</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L318">:318</a> float _shr_tkfit_2cm_dedx_U;         /**&lt; dE/dx of the leading shower on the U plane with the track fitting, use first 2 cm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L832">:832</a> _shr_tkfit_2cm_dedx_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1005">:1005</a> _shr_tkfit_2cm_dedx_U = calodEdx2cm;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1583">:1583</a> _shr_tkfit_2cm_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_2cm_dedx_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1707">:1707</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L317">:317</a> float _shr_tkfit_2cm_dedx_V;         /**&lt; dE/dx of the leading shower on the V plane with the track fitting, use first 2 cm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L831">:831</a> _shr_tkfit_2cm_dedx_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L990">:990</a> _shr_tkfit_2cm_dedx_V = calodEdx2cm;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1584">:1584</a> _shr_tkfit_2cm_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_2cm_dedx_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1706">:1706</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L316">:316</a> float _shr_tkfit_2cm_dedx_Y;         /**&lt; dE/dx of the leading shower on the Y plane with the track fitting, use first 2 cm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L830">:830</a> _shr_tkfit_2cm_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L975">:975</a> _shr_tkfit_2cm_dedx_Y = calodEdx2cm;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1582">:1582</a> _shr_tkfit_2cm_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_2cm_nhits_U/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1711">:1711</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L321">:321</a> unsigned int _shr_tkfit_2cm_nhits_U; /**&lt; Number of hits in the 1x4 cm box on the U plane with the track fitting, use first 2 cm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1006">:1006</a> _shr_tkfit_2cm_nhits_U = caloNpts2cm;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1586">:1586</a> _shr_tkfit_2cm_nhits_U = 0;</td></tr>
<tr><td>shr_tkfit_2cm_nhits_V/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1710">:1710</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L320">:320</a> unsigned int _shr_tkfit_2cm_nhits_V; /**&lt; Number of hits in the 1x4 cm box on the V plane with the track fitting, use first 2 cm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L991">:991</a> _shr_tkfit_2cm_nhits_V = caloNpts2cm;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1587">:1587</a> _shr_tkfit_2cm_nhits_V = 0;</td></tr>
<tr><td>shr_tkfit_2cm_nhits_Y/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1709">:1709</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L319">:319</a> unsigned int _shr_tkfit_2cm_nhits_Y; /**&lt; Number of hits in the 1x4 cm box on the Y plane with the track fitting, use first 2 cm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L976">:976</a> _shr_tkfit_2cm_nhits_Y = caloNpts2cm;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1585">:1585</a> _shr_tkfit_2cm_nhits_Y = 0;</td></tr>
<tr><td rowspan=2>shr_tkfit_dedx_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1669">:1669</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L296">:296</a> float _shr_tkfit_dedx_U;  /**&lt; dE/dx of the leading shower on the U plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L828">:828</a> _shr_tkfit_dedx_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L999">:999</a> _shr_tkfit_dedx_U = calodEdx;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1537">:1537</a> _shr_tkfit_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:956</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L209">:209</a> float _shr_tkfit_dedx_U; /**&lt; dE/dx of the leading shower on the U plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L557">:557</a> _shr_tkfit_dedx_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L608">:608</a> _shr_tkfit_dedx_U = dedx4cm_med;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L898">:898</a> _shr_tkfit_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_dedx_U_alt/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1680">:1680</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L301">:301</a> float _shr_tkfit_dedx_U_alt;  /**&lt; dE/dx of the leading shower on the U plane with the track fitting  [calculated using XYZ instead of RR]  */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1002">:1002</a> _shr_tkfit_dedx_U_alt = calodEdxXYZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1544">:1544</a> _shr_tkfit_dedx_U_alt = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_tkfit_dedx_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1668">:1668</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L295">:295</a> float _shr_tkfit_dedx_V;  /**&lt; dE/dx of the leading shower on the V plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L827">:827</a> _shr_tkfit_dedx_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L984">:984</a> _shr_tkfit_dedx_V = calodEdx;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1538">:1538</a> _shr_tkfit_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:955</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L208">:208</a> float _shr_tkfit_dedx_V; /**&lt; dE/dx of the leading shower on the V plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L556">:556</a> _shr_tkfit_dedx_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L603">:603</a> _shr_tkfit_dedx_V = dedx4cm_med;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L899">:899</a> _shr_tkfit_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_dedx_V_alt/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1679">:1679</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L300">:300</a> float _shr_tkfit_dedx_V_alt;  /**&lt; dE/dx of the leading shower on the V plane with the track fitting  [calculated using XYZ instead of RR]  */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L987">:987</a> _shr_tkfit_dedx_V_alt = calodEdxXYZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1545">:1545</a> _shr_tkfit_dedx_V_alt = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_tkfit_dedx_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1667">:1667</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L294">:294</a> float _shr_tkfit_dedx_Y;  /**&lt; dE/dx of the leading shower on the Y plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L826">:826</a> _shr_tkfit_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L969">:969</a> _shr_tkfit_dedx_Y = calodEdx;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1536">:1536</a> _shr_tkfit_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:954</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L207">:207</a> float _shr_tkfit_dedx_Y; /**&lt; dE/dx of the leading shower on the Y plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L555">:555</a> _shr_tkfit_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L598">:598</a> _shr_tkfit_dedx_Y = dedx4cm_med;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L897">:897</a> _shr_tkfit_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_dedx_Y_alt/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1678">:1678</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L299">:299</a> float _shr_tkfit_dedx_Y_alt;  /**&lt; dE/dx of the leading shower on the Y plane with the track fitting  [calculated using XYZ instead of RR]  */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L972">:972</a> _shr_tkfit_dedx_Y_alt = calodEdxXYZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1543">:1543</a> _shr_tkfit_dedx_Y_alt = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_dedx_max/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1670">:1670</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L297">:297</a> float _shr_tkfit_dedx_max;  /**&lt; dE/dx of the leading shower on the plane with most hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1015">:1015</a> _shr_tkfit_dedx_max = _shr_tkfit_dedx_Y;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1016">:1016</a> if (_shr_tkfit_nhits_U &gt; _shr_tkfit_nhits_Y) _shr_tkfit_dedx_max = _shr_tkfit_dedx_U;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1017">:1017</a> if ( (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_Y) &amp;&amp; (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_U) ) _shr_tkfit_dedx_max = _shr_tkfit_dedx_V;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1539">:1539</a> _shr_tkfit_dedx_max = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_dedx_nhits_u_v ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L592">:592</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L480">:480</a> _shr_tkfit_dedx_nhits_u_v.back() = caloNpts;</td></tr>
<tr><td>shr_tkfit_dedx_nhits_v_v ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L593">:593</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L486">:486</a> _shr_tkfit_dedx_nhits_v_v.back() = caloNpts;</td></tr>
<tr><td>shr_tkfit_dedx_nhits_y_v ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L594">:594</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L492">:492</a> _shr_tkfit_dedx_nhits_y_v.back() = caloNpts;</td></tr>
<tr><td>shr_tkfit_dedx_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L584">:584</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L479">:479</a> _shr_tkfit_dedx_u_v.back() = calodEdx;</td></tr>
<tr><td>shr_tkfit_dedx_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L585">:585</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L485">:485</a> _shr_tkfit_dedx_v_v.back() = calodEdx;</td></tr>
<tr><td>shr_tkfit_dedx_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L586">:586</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L491">:491</a> _shr_tkfit_dedx_y_v.back() = calodEdx;</td></tr>
<tr><td>shr_tkfit_gap05_dedx_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1714">:1714</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L325">:325</a> float _shr_tkfit_gap05_dedx_U;         /**&lt; dE/dx of the leading shower on the U plane with the track fitting, skip first 5 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L841">:841</a> _shr_tkfit_gap05_dedx_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1007">:1007</a> _shr_tkfit_gap05_dedx_U = calodEdxgap05;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1595">:1595</a> _shr_tkfit_gap05_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_gap05_dedx_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1713">:1713</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L324">:324</a> float _shr_tkfit_gap05_dedx_V;         /**&lt; dE/dx of the leading shower on the V plane with the track fitting, skip first 5 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L840">:840</a> _shr_tkfit_gap05_dedx_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L992">:992</a> _shr_tkfit_gap05_dedx_V = calodEdxgap05;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1596">:1596</a> _shr_tkfit_gap05_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_gap05_dedx_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1712">:1712</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L323">:323</a> float _shr_tkfit_gap05_dedx_Y;         /**&lt; dE/dx of the leading shower on the Y plane with the track fitting, skip first 5 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L839">:839</a> _shr_tkfit_gap05_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L977">:977</a> _shr_tkfit_gap05_dedx_Y = calodEdxgap05;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1594">:1594</a> _shr_tkfit_gap05_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_gap05_nhits_U/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1717">:1717</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L328">:328</a> unsigned int _shr_tkfit_gap05_nhits_U; /**&lt; Number of hits in the 1x4 cm box on the U plane with the track fitting, skip first 5 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1008">:1008</a> _shr_tkfit_gap05_nhits_U = caloNptsgap05;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1598">:1598</a> _shr_tkfit_gap05_nhits_U = 0;</td></tr>
<tr><td>shr_tkfit_gap05_nhits_V/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1716">:1716</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L327">:327</a> unsigned int _shr_tkfit_gap05_nhits_V; /**&lt; Number of hits in the 1x4 cm box on the V plane with the track fitting, skip first 5 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L993">:993</a> _shr_tkfit_gap05_nhits_V = caloNptsgap05;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1599">:1599</a> _shr_tkfit_gap05_nhits_V = 0;</td></tr>
<tr><td>shr_tkfit_gap05_nhits_Y/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1715">:1715</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L326">:326</a> unsigned int _shr_tkfit_gap05_nhits_Y; /**&lt; Number of hits in the 1x4 cm box on the Y plane with the track fitting, skip first 5 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L978">:978</a> _shr_tkfit_gap05_nhits_Y = caloNptsgap05;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1597">:1597</a> _shr_tkfit_gap05_nhits_Y = 0;</td></tr>
<tr><td>shr_tkfit_gap10_dedx_U/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1720">:1720</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L332">:332</a> float _shr_tkfit_gap10_dedx_U;         /**&lt; dE/dx of the leading shower on the U plane with the track fitting, skip first 10 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L844">:844</a> _shr_tkfit_gap10_dedx_U = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1009">:1009</a> _shr_tkfit_gap10_dedx_U = calodEdxgap10;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1602">:1602</a> _shr_tkfit_gap10_dedx_U = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_gap10_dedx_V/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1719">:1719</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L331">:331</a> float _shr_tkfit_gap10_dedx_V;         /**&lt; dE/dx of the leading shower on the V plane with the track fitting, skip first 10 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L843">:843</a> _shr_tkfit_gap10_dedx_V = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L994">:994</a> _shr_tkfit_gap10_dedx_V = calodEdxgap10;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1603">:1603</a> _shr_tkfit_gap10_dedx_V = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_gap10_dedx_Y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1718">:1718</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L330">:330</a> float _shr_tkfit_gap10_dedx_Y;         /**&lt; dE/dx of the leading shower on the Y plane with the track fitting, skip first 10 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L842">:842</a> _shr_tkfit_gap10_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L979">:979</a> _shr_tkfit_gap10_dedx_Y = calodEdxgap10;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1601">:1601</a> _shr_tkfit_gap10_dedx_Y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_gap10_dedx_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L588">:588</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L507">:507</a> _shr_tkfit_gap10_dedx_u_v.back() = calodEdx;</td></tr>
<tr><td>shr_tkfit_gap10_dedx_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L589">:589</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L503">:503</a> _shr_tkfit_gap10_dedx_v_v.back() = calodEdx;</td></tr>
<tr><td>shr_tkfit_gap10_dedx_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L590">:590</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L499">:499</a> _shr_tkfit_gap10_dedx_y_v.back() = calodEdx;</td></tr>
<tr><td>shr_tkfit_gap10_nhits_U/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1723">:1723</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L335">:335</a> unsigned int _shr_tkfit_gap10_nhits_U; /**&lt; Number of hits in the 1x4 cm box on the U plane with the track fitting, skip first 10 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1010">:1010</a> _shr_tkfit_gap10_nhits_U = caloNptsgap10;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1605">:1605</a> _shr_tkfit_gap10_nhits_U = 0;</td></tr>
<tr><td>shr_tkfit_gap10_nhits_V/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1722">:1722</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L334">:334</a> unsigned int _shr_tkfit_gap10_nhits_V; /**&lt; Number of hits in the 1x4 cm box on the V plane with the track fitting, skip first 10 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L995">:995</a> _shr_tkfit_gap10_nhits_V = caloNptsgap10;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1606">:1606</a> _shr_tkfit_gap10_nhits_V = 0;</td></tr>
<tr><td>shr_tkfit_gap10_nhits_Y/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1721">:1721</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L333">:333</a> unsigned int _shr_tkfit_gap10_nhits_Y; /**&lt; Number of hits in the 1x4 cm box on the Y plane with the track fitting, skip first 10 mm */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L980">:980</a> _shr_tkfit_gap10_nhits_Y = caloNptsgap10;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1604">:1604</a> _shr_tkfit_gap10_nhits_Y = 0;</td></tr>
<tr><td rowspan=2>shr_tkfit_nhits_U/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1673">:1673</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L305">:305</a> unsigned int _shr_tkfit_nhits_U; /**&lt; Number of hits in the 1x4 cm box on the U plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1001">:1001</a> _shr_tkfit_nhits_U = caloNpts;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1016">:1016</a> if (_shr_tkfit_nhits_U &gt; _shr_tkfit_nhits_Y) _shr_tkfit_dedx_max = _shr_tkfit_dedx_U;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1017">:1017</a> if ( (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_Y) &amp;&amp; (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_U) ) _shr_tkfit_dedx_max = _shr_tkfit_dedx_V;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1541">:1541</a> _shr_tkfit_nhits_U = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:959</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L213">:213</a> unsigned int _shr_tkfit_nhits_U; /**&lt; Number of hits in the 1x4 cm box on the U plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L609">:609</a> _shr_tkfit_nhits_U = dedx4cm.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L901">:901</a> _shr_tkfit_nhits_U = 0;</td></tr>
<tr><td>shr_tkfit_nhits_U_alt/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1683">:1683</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L309">:309</a> unsigned int _shr_tkfit_nhits_U_alt; /**&lt; Number of hits in the 1x4 cm box on the U plane with the track fitting [calculated using XYZ instead of RR] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1003">:1003</a> _shr_tkfit_nhits_U_alt = caloNptsXYZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1547">:1547</a> _shr_tkfit_nhits_U_alt = 0;</td></tr>
<tr><td rowspan=2>shr_tkfit_nhits_V/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1672">:1672</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L304">:304</a> unsigned int _shr_tkfit_nhits_V; /**&lt; Number of hits in the 1x4 cm box on the V plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L986">:986</a> _shr_tkfit_nhits_V = caloNpts;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1017">:1017</a> if ( (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_Y) &amp;&amp; (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_U) ) _shr_tkfit_dedx_max = _shr_tkfit_dedx_V;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1542">:1542</a> _shr_tkfit_nhits_V = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:958</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L212">:212</a> unsigned int _shr_tkfit_nhits_V; /**&lt; Number of hits in the 1x4 cm box on the V plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L604">:604</a> _shr_tkfit_nhits_V = dedx4cm.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L902">:902</a> _shr_tkfit_nhits_V = 0;</td></tr>
<tr><td>shr_tkfit_nhits_V_alt/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1682">:1682</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L308">:308</a> unsigned int _shr_tkfit_nhits_V_alt; /**&lt; Number of hits in the 1x4 cm box on the V plane with the track fitting  [calculated using XYZ instead of RR] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L988">:988</a> _shr_tkfit_nhits_V_alt = caloNptsXYZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1548">:1548</a> _shr_tkfit_nhits_V_alt = 0;</td></tr>
<tr><td rowspan=2>shr_tkfit_nhits_Y/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1671">:1671</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L303">:303</a> unsigned int _shr_tkfit_nhits_Y; /**&lt; Number of hits in the 1x4 cm box on the Y plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L971">:971</a> _shr_tkfit_nhits_Y = caloNpts;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1016">:1016</a> if (_shr_tkfit_nhits_U &gt; _shr_tkfit_nhits_Y) _shr_tkfit_dedx_max = _shr_tkfit_dedx_U;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1017">:1017</a> if ( (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_Y) &amp;&amp; (_shr_tkfit_nhits_V &gt; _shr_tkfit_nhits_U) ) _shr_tkfit_dedx_max = _shr_tkfit_dedx_V;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1540">:1540</a> _shr_tkfit_nhits_Y = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:957</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L211">:211</a> unsigned int _shr_tkfit_nhits_Y; /**&lt; Number of hits in the 1x4 cm box on the Y plane with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L599">:599</a> _shr_tkfit_nhits_Y = dedx4cm.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L900">:900</a> _shr_tkfit_nhits_Y = 0;</td></tr>
<tr><td>shr_tkfit_nhits_Y_alt/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1681">:1681</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L307">:307</a> unsigned int _shr_tkfit_nhits_Y_alt; /**&lt; Number of hits in the 1x4 cm box on the Y plane with the track fitting [calculated using XYZ instead of RR] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L973">:973</a> _shr_tkfit_nhits_Y_alt = caloNptsXYZ;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1546">:1546</a> _shr_tkfit_nhits_Y_alt = 0;</td></tr>
<tr><td>shr_tkfit_nhits_v ("std::vector< int >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L569">:569</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L402">:402</a> _shr_tkfit_nhits_v.back() = tk-&gt;CountValidPoints();</td></tr>
<tr><td>shr_tkfit_npoints/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1685">:1685</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L281">:281</a> int _shr_tkfit_npoints;      // number of points associated to shower fitted track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L856">:856</a> _shr_tkfit_npoints = tk-&gt;NumberTrajectoryPoints();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1560">:1560</a> _shr_tkfit_npoints = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_npointsvalid/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1686">:1686</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L282">:282</a> int _shr_tkfit_npointsvalid; // number of VALID points associated to shower fitted track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L857">:857</a> _shr_tkfit_npointsvalid = tk-&gt;CountValidPoints();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1561">:1561</a> _shr_tkfit_npointsvalid = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td rowspan=2>shr_tkfit_phi/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1657">:1657</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L292">:292</a> float _shr_tkfit_phi;     /**&lt; Phi angle of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L824">:824</a> _shr_tkfit_phi = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L875">:875</a> _shr_tkfit_phi = tk-&gt;StartDirection().Phi();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1534">:1534</a> _shr_tkfit_phi = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:944</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L205">:205</a> float _shr_tkfit_phi;  /**&lt; Phi angle of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L553">:553</a> _shr_tkfit_phi = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L571">:571</a> _shr_tkfit_phi = tk-&gt;StartDirection().Phi();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L895">:895</a> _shr_tkfit_phi = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_phi_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L578">:578</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L410">:410</a> _shr_tkfit_phi_v.back() = tk-&gt;StartDirection().Phi();</td></tr>
<tr><td>shr_tkfit_pitch_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L580">:580</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_tkfit_pitch_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L581">:581</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_tkfit_pitch_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L582">:582</a></td>
<td></td>
<td></td></tr>
<tr><td>shr_tkfit_start_U_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L574">:574</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L407">:407</a> _shr_tkfit_start_U_v.back() = searchingfornues::YZtoPlanecoordinate(_shr_tkfit_start_y_v.back(), _shr_tkfit_start_z_v.back(), 0);</td></tr>
<tr><td>shr_tkfit_start_V_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L575">:575</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L408">:408</a> _shr_tkfit_start_V_v.back() = searchingfornues::YZtoPlanecoordinate(_shr_tkfit_start_y_v.back(), _shr_tkfit_start_z_v.back(), 1);</td></tr>
<tr><td rowspan=2>shr_tkfit_start_x/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1653">:1653</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L286">:286</a> float _shr_tkfit_start_x; /**&lt; Start x coordinate of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L820">:820</a> _shr_tkfit_start_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L864">:864</a> _shr_tkfit_start_x = tk-&gt;Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1514">:1514</a> _shr_tkfit_start_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:940</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L199">:199</a> float _shr_tkfit_start_x; /**&lt; Start x coordinate of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L549">:549</a> _shr_tkfit_start_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L567">:567</a> _shr_tkfit_start_x = tk-&gt;Start().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L888">:888</a> _shr_tkfit_start_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_start_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L570">:570</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L403">:403</a> _shr_tkfit_start_x_v.back() = tk-&gt;Start().X();</td></tr>
<tr><td rowspan=2>shr_tkfit_start_y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1654">:1654</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L287">:287</a> float _shr_tkfit_start_y; /**&lt; Start y coordinate of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L821">:821</a> _shr_tkfit_start_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L865">:865</a> _shr_tkfit_start_y = tk-&gt;Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1515">:1515</a> _shr_tkfit_start_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:941</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L200">:200</a> float _shr_tkfit_start_y; /**&lt; Start y coordinate of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L550">:550</a> _shr_tkfit_start_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L568">:568</a> _shr_tkfit_start_y = tk-&gt;Start().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L889">:889</a> _shr_tkfit_start_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_start_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L571">:571</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L404">:404</a> _shr_tkfit_start_y_v.back() = tk-&gt;Start().Y();</td></tr>
<tr><td rowspan=2>shr_tkfit_start_z/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1655">:1655</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L288">:288</a> float _shr_tkfit_start_z; /**&lt; Start z coordinate of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L822">:822</a> _shr_tkfit_start_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L866">:866</a> _shr_tkfit_start_z = tk-&gt;Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1516">:1516</a> _shr_tkfit_start_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:942</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L201">:201</a> float _shr_tkfit_start_z; /**&lt; Start z coordinate of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L551">:551</a> _shr_tkfit_start_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L569">:569</a> _shr_tkfit_start_z = tk-&gt;Start().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L890">:890</a> _shr_tkfit_start_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_start_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L572">:572</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L405">:405</a> _shr_tkfit_start_z_v.back() = tk-&gt;Start().Z();</td></tr>
<tr><td rowspan=2>shr_tkfit_theta/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1656">:1656</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L293">:293</a> float _shr_tkfit_theta;   /**&lt; Track angle of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L825">:825</a> _shr_tkfit_theta = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L876">:876</a> _shr_tkfit_theta = tk-&gt;StartDirection().Theta();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1535">:1535</a> _shr_tkfit_theta = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:943</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L206">:206</a> float _shr_tkfit_theta; /**&lt; Track angle of the leading shower obtained with the track fitting */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L554">:554</a> _shr_tkfit_theta = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L572">:572</a> _shr_tkfit_theta = tk-&gt;StartDirection().Theta();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L896">:896</a> _shr_tkfit_theta = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_tkfit_theta_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/ShowerAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L577">:577</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/ShowerAnalysis_tool.cc#L411">:411</a> _shr_tkfit_theta_v.back() = tk-&gt;StartDirection().Theta();</td></tr>
<tr><td>shr_trkfitmedangle/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1687">:1687</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L284">:284</a> float _shr_trkfitmedangle; // median angle for first N cm (default 10) for track-fitter track</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L860">:860</a> _shr_trkfitmedangle = searchingfornues::GetTrackRMSDeflection(tk, 10.);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1563">:1563</a> _shr_trkfitmedangle = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shr_x/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L364">:364</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L91">:91</a> float _shr_x, _shr_y, _shr_z;                            // shower start poisition</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L227">:227</a> _shr_x = shr-&gt;ShowerStart().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L387">:387</a> _shr_x = 0;</td></tr>
<tr><td>shr_y/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L365">:365</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L91">:91</a> float _shr_x, _shr_y, _shr_z;                            // shower start poisition</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L228">:228</a> _shr_y = shr-&gt;ShowerStart().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L388">:388</a> _shr_y = 0;</td></tr>
<tr><td>shr_z/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/ShowerSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L366">:366</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L91">:91</a> float _shr_x, _shr_y, _shr_z;                            // shower start poisition</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L229">:229</a> _shr_z = shr-&gt;ShowerStart().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/ShowerSelection_tool.cc#L389">:389</a> _shr_z = 0;</td></tr>
<tr><td>shrclusdir0/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1808">:1808</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L251">:251</a> float _shrclusdir0, _shrclusdir1, _shrclusdir2;        /**&lt; 2D charge-weighted direction of shower hits calculated from neutrino vertex w.r.t. vertical in plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L800">:800</a> _shrclusdir0  = clusterdir;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1530">:1530</a> _shrclusdir0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrclusdir1/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1809">:1809</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L251">:251</a> float _shrclusdir0, _shrclusdir1, _shrclusdir2;        /**&lt; 2D charge-weighted direction of shower hits calculated from neutrino vertex w.r.t. vertical in plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L806">:806</a> _shrclusdir1  = clusterdir;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1531">:1531</a> _shrclusdir1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrclusdir2/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1810">:1810</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L251">:251</a> float _shrclusdir0, _shrclusdir1, _shrclusdir2;        /**&lt; 2D charge-weighted direction of shower hits calculated from neutrino vertex w.r.t. vertical in plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L812">:812</a> _shrclusdir2  = clusterdir;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1532">:1532</a> _shrclusdir2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrclusfrac0/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1804">:1804</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L250">:250</a> float _shrclusfrac0, _shrclusfrac1, _shrclusfrac2;        /**&lt; what fraction of the total charge does the dominant shower sub-cluster carry? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L799">:799</a> _shrclusfrac0 = hitfracmax;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1526">:1526</a> _shrclusfrac0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrclusfrac1/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1805">:1805</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L250">:250</a> float _shrclusfrac0, _shrclusfrac1, _shrclusfrac2;        /**&lt; what fraction of the total charge does the dominant shower sub-cluster carry? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L805">:805</a> _shrclusfrac1 = hitfracmax;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1527">:1527</a> _shrclusfrac1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrclusfrac2/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1806">:1806</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L250">:250</a> float _shrclusfrac0, _shrclusfrac1, _shrclusfrac2;        /**&lt; what fraction of the total charge does the dominant shower sub-cluster carry? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L811">:811</a> _shrclusfrac2 = hitfracmax;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1528">:1528</a> _shrclusfrac2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>shrdist/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L176">:176</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L139">:139</a> _shrdist = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L408">:408</a> _shrdist = 1e6;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:158</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L193">:193</a> _shrdist = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L387">:387</a> _shrdist = 1e6;</td></tr>
<tr><td rowspan=2>shrdot/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L175">:175</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L138">:138</a> _shrdot = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L407">:407</a> _shrdot = 1e6;</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:156</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L192">:192</a> _shrdot = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L386">:386</a> _shrdot = 1e6;</td></tr>
<tr><td rowspan=2>shrenergy/F</td>
<td>_event_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L170">:170</a></td>
<td></td>
<td></td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc:180</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L140">:140</a> _shrenergy = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L251">:251</a> _shrenergy = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L270">:270</a> _shrenergy = shr-&gt;Energy()[2];</td></tr>
<tr><td>shrenergy1/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L159">:159</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L194">:194</a> _shrenergy1 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L294">:294</a> _shrenergy1 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L313">:313</a> _shrenergy1 = shr-&gt;Energy()[2];</td></tr>
<tr><td>shrenergy2/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L160">:160</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L195">:195</a> _shrenergy2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L295">:295</a> _shrenergy2 = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L319">:319</a> _shrenergy2 = shr-&gt;Energy()[2];</td></tr>
<tr><td>shrmoliereavg/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1688">:1688</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L256">:256</a> float _shrmoliereavg; /**&lt; avg of moliere angle */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1565">:1565</a> _shrmoliereavg = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrmoliererms/f</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1689">:1689</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L257">:257</a> float _shrmoliererms; /**&lt; rms of moliere angle */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1566">:1566</a> _shrmoliererms = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>shrpurity/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L155">:155</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L199">:199</a> _shrpurity = -1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L340">:340</a> _shrpurity = 0;</td></tr>
<tr><td>shrscore1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L414">:414</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L296">:296</a> _shrscore1 = GetTrackShowerScore(pfp_pxy_v.at(i1));<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L639">:639</a> _shrscore1 = -1;</td></tr>
<tr><td>shrscore2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/Pi0Selection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L415">:415</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L297">:297</a> _shrscore2 = GetTrackShowerScore(pfp_pxy_v.at(i2));<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/Pi0Selection_tool.cc#L640">:640</a> _shrscore2 = -1;</td></tr>
<tr><td>shrsubclusters0/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1800">:1800</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L248">:248</a> int _shrsubclusters0, _shrsubclusters1, _shrsubclusters2; /**&lt; in how many sub-clusters can the shower be broken based on proximity clustering? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L798">:798</a> _shrsubclusters0 = nclus;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1522">:1522</a> _shrsubclusters0 = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>shrsubclusters1/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1801">:1801</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L248">:248</a> int _shrsubclusters0, _shrsubclusters1, _shrsubclusters2; /**&lt; in how many sub-clusters can the shower be broken based on proximity clustering? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L804">:804</a> _shrsubclusters1 = nclus;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1523">:1523</a> _shrsubclusters1 = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>shrsubclusters2/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1802">:1802</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L248">:248</a> int _shrsubclusters0, _shrsubclusters1, _shrsubclusters2; /**&lt; in how many sub-clusters can the shower be broken based on proximity clustering? */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L810">:810</a> _shrsubclusters2 = nclus;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1524">:1524</a> _shrsubclusters2 = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>simphoton_number_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SimPhoton_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L181">:181</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L154">:154</a> _simphoton_number_v.at(ch) = simphoton.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L177">:177</a> _simphoton_number_v = std::vector&lt;float&gt;(32,0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L192">:192</a> _simphoton_number_v = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td>simphoton_tmax_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SimPhoton_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L183">:183</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L165">:165</a> _simphoton_tmax_v.at(ch) = tmax;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L179">:179</a> _simphoton_tmax_v   = std::vector&lt;float&gt;(32,0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L194">:194</a> _simphoton_tmax_v   = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td>simphoton_tmin_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SimPhoton_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L182">:182</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L164">:164</a> _simphoton_tmin_v.at(ch) = tmin;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L178">:178</a> _simphoton_tmin_v   = std::vector&lt;float&gt;(32,0);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SimPhoton_tool.cc#L193">:193</a> _simphoton_tmin_v   = std::vector&lt;float&gt;(32,0);</td></tr>
<tr><td>slclustfrac/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1178">:1178</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L269">:269</a> float slclustfrac; //fraction of clustered hits in the slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L908">:908</a> slclustfrac = 0.;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L910">:910</a> slclustfrac += n;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L911">:911</a> slclustfrac /= float(slnhits);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1369">:1369</a> slclustfrac = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>slgamnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L401">:401</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L342">:342</a> slgamnhits = nslgamhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L438">:438</a> slgamnhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slice_id/i</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1175">:1175</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L619">:619</a> _slice_id = slice_pxy_v.at(0)-&gt;ID();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1346">:1346</a> _slice_id = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>slice_pe_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/FlashMatching_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L378">:378</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L95">:95</a> std::vector&lt;float&gt; _slice_pe_v; //* hypothesized PE spectrum based on TPC charge across PMT array *//</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/FlashMatching_tool.cc#L324">:324</a> _slice_pe_v = beamFlash.m_peHypSpectrum;</td></tr>
<tr><td>slice_topo_score_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1176">:1176</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L434">:434</a> _slice_topo_score_v = temp_slice_topo_score_v;</td></tr>
<tr><td>slicehit_peaktime (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L409">:409</a></td>
<td></td>
<td></td></tr>
<tr><td>slicehit_plane (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L411">:411</a></td>
<td></td>
<td></td></tr>
<tr><td>slicehit_wire (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L410">:410</a></td>
<td></td>
<td></td></tr>
<tr><td>sllepnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L396">:396</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L337">:337</a> sllepnhits = nsllephits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L433">:433</a> sllepnhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slneunhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L400">:400</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L341">:341</a> slneunhits = nslneuhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L437">:437</a> slneunhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1145">:1145</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L255">:255</a> int slnhits;                     // number of hits in slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L615">:615</a> slnhits = slicehits.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1349">:1349</a> slnhits = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>slnunhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L395">:395</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L336">:336</a> slnunhits = nsllephits + nslprohits + nslpi1hits + nslpi0hits + nslneuhits + nslgamhits + nslothhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L432">:432</a> slnunhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slothnhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L402">:402</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L343">:343</a> slothnhits = nslothhits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L439">:439</a> slothnhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slpdg/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1144">:1144</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L254">:254</a> int slpdg;                       // PDG code of primary pfp in slice</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L607">:607</a> slpdg = pfp-&gt;PdgCode();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1345">:1345</a> slpdg = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>slpi0nhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L399">:399</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L340">:340</a> slpi0nhits = nslpi0hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L436">:436</a> slpi0nhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slpi1nhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L398">:398</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L339">:339</a> slpi1nhits = nslpi1hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L435">:435</a> slpi1nhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>slpronhits/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/SlicePurCompl_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L397">:397</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L338">:338</a> slpronhits = nslprohits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/SlicePurCompl_tool.cc#L434">:434</a> slpronhits = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>sps_contained_fraction/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1837">:1837</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L339">:339</a> float _sps_contained_fraction; /**&lt; Fraction of SpacePoints of the PFParticles contained in the fiducial volume */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1381">:1381</a> _sps_contained_fraction = float(sps_fv) / float(sps_all);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1622">:1622</a> _sps_contained_fraction = 0;</td></tr>
<tr><td rowspan=9>sub/I</td>
<td>NeutrinoSelectionFilter</td>
<td>Selection/NeutrinoSelectionFilter_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L170">:170</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L213">:213</a> _sub = e.subRun();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L402">:402</a> _sub = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/CRTApproachAnalysis_tool.cc:324</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L101">:101</a> int   _run, _sub, _evt;       // event info</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L164">:164</a> _sub = e.subRun();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CRTApproachAnalysis_tool.cc#L315">:315</a> _sub     = std::numeric_limits&lt;int&gt;::min();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/GammaTruthStudies_module.cc:142</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L117">:117</a> _sub = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/GammaTruthStudies_module.cc#L172">:172</a> _sub = e.subRun();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc:164</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L203">:203</a> _sub = e.subRun();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/ProtonTruthStudies_module.cc:134</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonTruthStudies_module.cc#L158">:158</a> _sub = e.subRun();</td></tr>
<tr><td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc:144</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L213">:213</a> _sub = e.subRun();</td></tr>
<tr><td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:134</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L156">:156</a> _sub = e.subRun();</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc:115</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L149">:149</a> _sub = e.subRun();</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:118</td>
<td></td>
<td></td></tr>
<tr><td>sub/i</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L786">:786</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L346">:346</a> _sub = e.subRun();</td></tr>
<tr><td rowspan=3>subRun/I</td>
<td>EventWeights</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L497">:497</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L153">:153</a> _subRun = evt.subRun();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L591">:591</a> _subRun = -1;</td></tr>
<tr><td>SubRun</td>
<td>Selection/NeutrinoSelectionFilter_module.cc:175</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L88">:88</a> int _sub_sr; // The subRun number</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/NeutrinoSelectionFilter_module.cc#L420">:420</a> _sub_sr = subrun.subRun();</td></tr>
<tr><td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc:323</td>
<td></td>
<td></td></tr>
<tr><td>subcluster/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1799">:1799</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L816">:816</a> _subcluster = _shrsubclusters0 + _shrsubclusters1 + _shrsubclusters2;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1521">:1521</a> _subcluster = std::numeric_limits&lt;int&gt;::lowest();</td></tr>
<tr><td>swtrig/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1140">:1140</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L476">:476</a> _swtrig = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L478">:478</a> _swtrig = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L519">:519</a> _swtrig = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L521">:521</a> _swtrig = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1219">:1219</a> _swtrig = 1;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1247">:1247</a> _swtrig = 0;</td></tr>
<tr><td>swtrig_post/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1028">:1028</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L164">:164</a> int _swtrig_post;     // software trigger with beam on  window after  sw trigger change</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L500">:500</a> _swtrig_post = triggerHandle-&gt;passedAlgo(triggerName[j]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1221">:1221</a> _swtrig_post = 1;</td></tr>
<tr><td>swtrig_post_ext/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1030">:1030</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L166">:166</a> int _swtrig_post_ext; // software trigger with beam off window after  sw trigger change</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L494">:494</a> _swtrig_post_ext = triggerHandle-&gt;passedAlgo(triggerName[j]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1223">:1223</a> _swtrig_post_ext = 1;</td></tr>
<tr><td>swtrig_pre/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1027">:1027</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L163">:163</a> int _swtrig_pre;      // software trigger with beam on  window before sw trigger change</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L497">:497</a> _swtrig_pre = triggerHandle-&gt;passedAlgo(triggerName[j]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1220">:1220</a> _swtrig_pre = 1;</td></tr>
<tr><td>swtrig_pre_ext/I</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1029">:1029</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L165">:165</a> int _swtrig_pre_ext;  // software trigger with beam off window before sw trigger change</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L491">:491</a> _swtrig_pre_ext = triggerHandle-&gt;passedAlgo(triggerName[j]);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1222">:1222</a> _swtrig_pre_ext = 1;</td></tr>
<tr><td>theta/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1036">:1036</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L175">:175</a> float _theta; /**&lt; angle between incoming and outgoing leptons, in radians */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1214">:1214</a> _theta = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1495">:1495</a> _theta = neutrino.Theta();</td></tr>
<tr><td>through/I</td>
<td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L122">:122</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L232">:232</a> _through = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L239">:239</a> _through = 1;</td></tr>
<tr><td>time/F</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L325">:325</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>tksh_angle/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1734">:1734</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L166">:166</a> float _tksh_angle;                 /**&lt; Angle between leading shower vertex and longest track vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1376">:1376</a> _tksh_angle = trk_p.Dot(shr_p) / (trk_p.Mag() * shr_p.Mag());<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1430">:1430</a> _tksh_angle = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:969</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L133">:133</a> float _tksh_angle; /**&lt; Angle between leading shower vertex and longest track vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L790">:790</a> _tksh_angle = trk_p.Dot(shr_p) / (trk_p.Mag() * shr_p.Mag());<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L825">:825</a> _tksh_angle = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>tksh_distance/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1733">:1733</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L165">:165</a> float _tksh_distance;              /**&lt; Distance between leading shower vertex and longest track vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1374">:1374</a> _tksh_distance = (trk_vtx - elec_vtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1429">:1429</a> _tksh_distance = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:968</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L132">:132</a> float _tksh_distance; /**&lt; Distance between leading shower vertex and longest track vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L789">:789</a> _tksh_distance = (trk_vtx - shr_vtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L824">:824</a> _tksh_distance = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>topological_score/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1177">:1177</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L257">:257</a> float _topo_score;               /**&lt; topological score of the slice */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L629">:629</a> _topo_score = pfParticlePropertiesMap.at(&quot;NuScore&quot;);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1347">:1347</a> _topo_score = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>totalPE/F</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L330">:330</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>total_hits_y/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1795">:1795</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L343">:343</a> unsigned int _total_hits_y; /**&lt; Total number of hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1617">:1617</a> _total_hits_y = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1007</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L219">:219</a> unsigned int _total_hits_y; /**&lt; Total number of hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L913">:913</a> _total_hits_y = 0;</td></tr>
<tr><td>trk1trk2hitdist0/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1791">:1791</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L254">:254</a> float _trk1trk2hitdist0, _trk1trk2hitdist1, _trk1trk2hitdist2;  /**&lt; distance between hits of 1st and 2nd tracks in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1356">:1356</a> _trk1trk2hitdist0 = trk1trk2hitdist_v[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1494">:1494</a> _trk1trk2hitdist0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk1trk2hitdist1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1792">:1792</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L254">:254</a> float _trk1trk2hitdist0, _trk1trk2hitdist1, _trk1trk2hitdist2;  /**&lt; distance between hits of 1st and 2nd tracks in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1357">:1357</a> _trk1trk2hitdist1 = trk1trk2hitdist_v[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1495">:1495</a> _trk1trk2hitdist1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk1trk2hitdist2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1793">:1793</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L254">:254</a> float _trk1trk2hitdist0, _trk1trk2hitdist1, _trk1trk2hitdist2;  /**&lt; distance between hits of 1st and 2nd tracks in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1358">:1358</a> _trk1trk2hitdist2 = trk1trk2hitdist_v[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1496">:1496</a> _trk1trk2hitdist2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk2_pfp_id/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1630">:1630</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L206">:206</a> size_t _trk2_pfp_id;         /**&lt; Index of the 2nd longest track in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1143">:1143</a> _trk2_pfp_id  = _trk_pfp_id;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1153">:1153</a> _trk2_pfp_id  = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1402">:1402</a> _trk2_pfp_id = 0;</td></tr>
<tr><td>trk2shrhitdist0/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1788">:1788</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L253">:253</a> float _trk2shrhitdist0, _trk2shrhitdist1, _trk2shrhitdist2;  /**&lt; distance between hits of shower and the 2nd track in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1352">:1352</a> _trk2shrhitdist0 = trk2shrhitdist_v[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1491">:1491</a> _trk2shrhitdist0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk2shrhitdist1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1789">:1789</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L253">:253</a> float _trk2shrhitdist0, _trk2shrhitdist1, _trk2shrhitdist2;  /**&lt; distance between hits of shower and the 2nd track in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1353">:1353</a> _trk2shrhitdist1 = trk2shrhitdist_v[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1492">:1492</a> _trk2shrhitdist1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk2shrhitdist2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1790">:1790</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L253">:253</a> float _trk2shrhitdist0, _trk2shrhitdist1, _trk2shrhitdist2;  /**&lt; distance between hits of shower and the 2nd track in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1354">:1354</a> _trk2shrhitdist2 = trk2shrhitdist_v[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1493">:1493</a> _trk2shrhitdist2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk3_pfp_id/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1632">:1632</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L207">:207</a> size_t _trk3_pfp_id;         /**&lt; Index of the 3rd longest track in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1140">:1140</a> _trk3_pfp_id  = _trk2_pfp_id;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1150">:1150</a> _trk3_pfp_id  = _trk2_pfp_id;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1160">:1160</a> _trk3_pfp_id  = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1404">:1404</a> _trk3_pfp_id = 0;</td></tr>
<tr><td>trk_avg_deflection_mean_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L869">:869</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_avg_deflection_separation_mean_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L871">:871</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_avg_deflection_stdev_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L870">:870</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_bkt_E/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1757">:1757</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L243">:243</a> float _trk_bkt_E;            /**&lt; Energy of the MCParticle matched to the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1180">:1180</a> _trk_bkt_E = E;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1479">:1479</a> _trk_bkt_E = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:989</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L194">:194</a> float _trk_bkt_E; /**&lt; Energy of the MCParticle matched to the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L731">:731</a> _trk_bkt_E = E;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L865">:865</a> _trk_bkt_E = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_bkt_completeness/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1756">:1756</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L242">:242</a> float _trk_bkt_completeness; /**&lt; Completeness of the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1179">:1179</a> _trk_bkt_completeness = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1478">:1478</a> _trk_bkt_completeness = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:988</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L193">:193</a> float _trk_bkt_completeness; /**&lt; Completeness of the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L730">:730</a> _trk_bkt_completeness = completeness;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L864">:864</a> _trk_bkt_completeness = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_bkt_pdg/I</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1754">:1754</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L244">:244</a> int _trk_bkt_pdg;            /**&lt; PDG code of the MCParticle matched to the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1177">:1177</a> _trk_bkt_pdg = PDG;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1476">:1476</a> _trk_bkt_pdg = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:986</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L195">:195</a> int _trk_bkt_pdg; /**&lt; PDG code of the MCParticle matched to the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L728">:728</a> _trk_bkt_pdg = PDG;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L862">:862</a> _trk_bkt_pdg = 0;</td></tr>
<tr><td rowspan=2>trk_bkt_purity/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1755">:1755</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L241">:241</a> float _trk_bkt_purity;       /**&lt; Purity of the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1178">:1178</a> _trk_bkt_purity = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1477">:1477</a> _trk_bkt_purity = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:987</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L192">:192</a> float _trk_bkt_purity; /**&lt; Purity of the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L729">:729</a> _trk_bkt_purity = purity;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L863">:863</a> _trk_bkt_purity = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_bragg_kaon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1769">:1769</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L217">:217</a> float _trk_bragg_kaon; /**&lt; Kaon Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1225">:1225</a> _trk_bragg_kaon = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, kaon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1465">:1465</a> _trk_bragg_kaon = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1001</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L170">:170</a> float _trk_bragg_kaon; /**&lt; Kaon Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L769">:769</a> _trk_bragg_kaon = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, kaon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L851">:851</a> _trk_bragg_kaon = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_bragg_mip/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1768">:1768</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L215">:215</a> float _trk_bragg_mip;  /**&lt; MIP Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1227">:1227</a> _trk_bragg_mip = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1463">:1463</a> _trk_bragg_mip = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1000</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L168">:168</a> float _trk_bragg_mip; /**&lt; MIP Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L771">:771</a> _trk_bragg_mip = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L849">:849</a> _trk_bragg_mip = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_bragg_mip_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L865">:865</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L712">:712</a> _trk_bragg_mip_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1097">:1097</a> _trk_bragg_mip_u = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 0);</td></tr>
<tr><td>trk_bragg_mip_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L788">:788</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mip_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L772">:772</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L157">:157</a> std::vector&lt;float&gt; _trk_bragg_mip_v; // Bragg PID value under the MIP hypothesis</td>
<td></td></tr>
<tr><td>trk_bragg_mip_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L874">:874</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L721">:721</a> _trk_bragg_mip_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1109">:1109</a> _trk_bragg_mip_v = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 1);</td></tr>
<tr><td>trk_bragg_mip_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L804">:804</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mip_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L883">:883</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L703">:703</a> _trk_bragg_mip_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1085">:1085</a> _trk_bragg_mip_y = searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 0, 2);</td></tr>
<tr><td rowspan=2>trk_bragg_mu/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1767">:1767</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L214">:214</a> float _trk_bragg_mu;   /**&lt; Muon Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1221">:1221</a> _trk_bragg_mu = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, muon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1462">:1462</a> _trk_bragg_mu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:999</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L167">:167</a> float _trk_bragg_mu; /**&lt; Muon Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L765">:765</a> _trk_bragg_mu = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, muon-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L848">:848</a> _trk_bragg_mu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_bragg_mu_alt_dir_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L790">:790</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mu_alt_dir_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L774">:774</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L159">:159</a> std::vector&lt;float&gt; _trk_bragg_mu_alt_dir_v; // Bragg PID value for the alternative direction</td>
<td></td></tr>
<tr><td>trk_bragg_mu_alt_dir_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L806">:806</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mu_fwd_preferred_u_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L793">:793</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mu_fwd_preferred_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L777">:777</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L162">:162</a> std::vector&lt;bool&gt; _trk_bragg_mu_fwd_preferred_v; // Whether _trk_bragg_mu_v uses the forward fit</td>
<td></td></tr>
<tr><td>trk_bragg_mu_fwd_preferred_v_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L809">:809</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mu_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L864">:864</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L711">:711</a> _trk_bragg_mu_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1095">:1095</a> _trk_bragg_mu_u = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 13, 0),</td></tr>
<tr><td>trk_bragg_mu_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L786">:786</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mu_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L770">:770</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L155">:155</a> std::vector&lt;float&gt; _trk_bragg_mu_v; // ... under the muon hypothesis ...</td>
<td></td></tr>
<tr><td>trk_bragg_mu_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L873">:873</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L720">:720</a> _trk_bragg_mu_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1107">:1107</a> _trk_bragg_mu_v = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 13, 1),</td></tr>
<tr><td>trk_bragg_mu_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L802">:802</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_mu_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L882">:882</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L702">:702</a> _trk_bragg_mu_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1083">:1083</a> _trk_bragg_mu_y = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 13, 2),</td></tr>
<tr><td rowspan=2>trk_bragg_p/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1766">:1766</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L213">:213</a> float _trk_bragg_p;    /**&lt; Proton Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1219">:1219</a> _trk_bragg_p = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, proton-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1461">:1461</a> _trk_bragg_p = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:998</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L166">:166</a> float _trk_bragg_p; /**&lt; Proton Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L763">:763</a> _trk_bragg_p = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, proton-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L847">:847</a> _trk_bragg_p = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_bragg_p_alt_dir_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L789">:789</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_p_alt_dir_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L773">:773</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L158">:158</a> std::vector&lt;float&gt; _trk_bragg_p_alt_dir_v; // Bragg PID value for the alternative direction</td>
<td></td></tr>
<tr><td>trk_bragg_p_alt_dir_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L805">:805</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_p_fwd_preferred_u_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L792">:792</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_p_fwd_preferred_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L776">:776</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L161">:161</a> std::vector&lt;bool&gt; _trk_bragg_p_fwd_preferred_v; // Whether _trk_bragg_p_v uses the forward fit</td>
<td></td></tr>
<tr><td>trk_bragg_p_fwd_preferred_v_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L808">:808</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_p_three_planes/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L890">:890</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L728">:728</a> _trk_bragg_p_three_planes = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1117">:1117</a> _trk_bragg_p_three_planes = searchingfornues::PID(pidpxy_v[0], &quot;ThreePlaneProtonPID&quot;, anab::kLikelihood, anab::kForward, 2212, -1);</td></tr>
<tr><td>trk_bragg_p_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L863">:863</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L710">:710</a> _trk_bragg_p_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1093">:1093</a> _trk_bragg_p_u = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 2212, 0),</td></tr>
<tr><td>trk_bragg_p_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L785">:785</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L170">:170</a> std::vector&lt;float&gt; _trk_bragg_p_u_v; // Same as above but in the u plane</td>
<td></td></tr>
<tr><td>trk_bragg_p_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L769">:769</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L154">:154</a> std::vector&lt;float&gt; _trk_bragg_p_v; // Largest bragg PID value under the proton hypothesis between forward &amp; backward fit in the w plane</td>
<td></td></tr>
<tr><td>trk_bragg_p_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L872">:872</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L719">:719</a> _trk_bragg_p_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1105">:1105</a> _trk_bragg_p_v = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 2212, 1),</td></tr>
<tr><td>trk_bragg_p_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L801">:801</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L186">:186</a> std::vector&lt;float&gt; _trk_bragg_p_v_v; // Same as above but in the v plane</td>
<td></td></tr>
<tr><td>trk_bragg_p_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L881">:881</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L701">:701</a> _trk_bragg_p_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1081">:1081</a> _trk_bragg_p_y = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, 2212, 2),</td></tr>
<tr><td rowspan=2>trk_bragg_pion/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1770">:1770</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L216">:216</a> float _trk_bragg_pion; /**&lt; Pion Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1223">:1223</a> _trk_bragg_pion = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, pion-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1464">:1464</a> _trk_bragg_pion = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1002</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L169">:169</a> float _trk_bragg_pion; /**&lt; Pion Bragg likelihood score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L767">:767</a> _trk_bragg_pion = std::max(searchingfornues::PID(pidpxy_v[0], &quot;BraggPeakLLH&quot;, anab::kLikelihood, anab::kForward, pion-&gt;PdgCode(), 2),<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L850">:850</a> _trk_bragg_pion = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_bragg_pion_alt_dir_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L791">:791</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_pion_alt_dir_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L775">:775</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L160">:160</a> std::vector&lt;float&gt; _trk_bragg_pion_alt_dir_v; // Bragg PID value for the alternative direction</td>
<td></td></tr>
<tr><td>trk_bragg_pion_alt_dir_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L807">:807</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_pion_fwd_preferred_u_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L794">:794</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_pion_fwd_preferred_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L778">:778</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L163">:163</a> std::vector&lt;bool&gt; _trk_bragg_pion_fwd_preferred_v; // Whether _trk_bragg_pion_v uses the forward fit</td>
<td></td></tr>
<tr><td>trk_bragg_pion_fwd_preferred_v_v ("std::vector< bool >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L810">:810</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_pion_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L787">:787</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_bragg_pion_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L771">:771</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L156">:156</a> std::vector&lt;float&gt; _trk_bragg_pion_v; // ... under the pion hypothesis ...</td>
<td></td></tr>
<tr><td>trk_bragg_pion_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L803">:803</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_calo_energy_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L847">:847</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L610">:610</a> _trk_calo_energy_u_v.back() = calo_energy;</td></tr>
<tr><td>trk_calo_energy_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L848">:848</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L618">:618</a> _trk_calo_energy_v_v.back() = calo_energy;</td></tr>
<tr><td>trk_calo_energy_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L849">:849</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L626">:626</a> _trk_calo_energy_y_v.back() = calo_energy;</td></tr>
<tr><td rowspan=2>trk_chimu/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1764">:1764</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L223">:223</a> float _trk_pidchimu;       /**&lt; Chi2 muon score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1229">:1229</a> _trk_pidchimu = chimu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1470">:1470</a> _trk_pidchimu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:996</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L176">:176</a> float _trk_pidchimu; /**&lt; Chi2 muon score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L773">:773</a> _trk_pidchimu = chimu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L856">:856</a> _trk_pidchimu = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_chimu_best/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1760">:1760</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L224">:224</a> float _trk_pidchimu_best;  /**&lt; Best Chi2 muon score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1128">:1128</a> _trk_pidchimu_best = chimu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1471">:1471</a> _trk_pidchimu_best = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:992</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L177">:177</a> float _trk_pidchimu_best; /**&lt; Best Chi2 muon score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L710">:710</a> _trk_pidchimu_best = chimu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L857">:857</a> _trk_pidchimu_best = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td rowspan=2>trk_chimu_worst/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1761">:1761</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L225">:225</a> float _trk_pidchimu_worst; /**&lt; Worst Chi2 muon score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1130">:1130</a> _trk_pidchimu_worst = chimu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1472">:1472</a> _trk_pidchimu_worst = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:993</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L178">:178</a> float _trk_pidchimu_worst; /**&lt; Worst Chi2 muon score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L712">:712</a> _trk_pidchimu_worst = chimu;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L858">:858</a> _trk_pidchimu_worst = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_chipr/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1763">:1763</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L219">:219</a> float _trk_pidchipr;       /**&lt; Chi2 proton score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1228">:1228</a> _trk_pidchipr = chipr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1466">:1466</a> _trk_pidchipr = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:995</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L172">:172</a> float _trk_pidchipr; /**&lt; Chi2 proton score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L772">:772</a> _trk_pidchipr = chipr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L852">:852</a> _trk_pidchipr = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td rowspan=2>trk_chipr_best/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1758">:1758</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L220">:220</a> float _trk_pidchipr_best;  /**&lt; Best Chi2 proton score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1122">:1122</a> _trk_pidchipr_best = chipr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1467">:1467</a> _trk_pidchipr_best = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:990</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L173">:173</a> float _trk_pidchipr_best; /**&lt; Best Chi2 proton score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L704">:704</a> _trk_pidchipr_best = chipr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L853">:853</a> _trk_pidchipr_best = std::numeric_limits&lt;float&gt;::max();</td></tr>
<tr><td rowspan=2>trk_chipr_worst/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1759">:1759</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L221">:221</a> float _trk_pidchipr_worst; /**&lt; Worst Chi2 proton score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1124">:1124</a> _trk_pidchipr_worst = chipr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1468">:1468</a> _trk_pidchipr_worst = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:991</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L174">:174</a> float _trk_pidchipr_worst; /**&lt; Worst Chi2 proton score amongst all the tracks */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L706">:706</a> _trk_pidchipr_worst = chipr;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L854">:854</a> _trk_pidchipr_worst = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_daughters/i</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L827">:827</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L175">:175</a> uint _trk_daughters; // number of track daughters</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L617">:617</a> _trk_daughters = this_num_trk_d;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L668">:668</a> _trk_daughters = std::numeric_limits&lt;uint&gt;::lowest();</td></tr>
<tr><td>trk_dir_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L841">:841</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L681">:681</a> _trk_dir_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1136">:1136</a> _trk_dir_x = trk-&gt;StartDirection().X();</td></tr>
<tr><td>trk_dir_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L818">:818</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_dir_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L842">:842</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L682">:682</a> _trk_dir_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1137">:1137</a> _trk_dir_y = trk-&gt;StartDirection().Y();</td></tr>
<tr><td>trk_dir_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L819">:819</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_dir_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L843">:843</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L683">:683</a> _trk_dir_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1138">:1138</a> _trk_dir_z = trk-&gt;StartDirection().Z();</td></tr>
<tr><td>trk_dir_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L820">:820</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_distance/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1752">:1752</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L201">:201</a> float _trk_distance;        /**&lt; Distance between longest track and reconstructed neutrino vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1197">:1197</a> _trk_distance = (trk_vtx - nu_vtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1438">:1438</a> _trk_distance = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:984</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L160">:160</a> float _trk_distance;  /**&lt; Distance between longest track and reconstructed neutrino vertex */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L747">:747</a> _trk_distance = (trk_vtx - nu_vtx).Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L830">:830</a> _trk_distance = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_distance/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L839">:839</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L679">:679</a> _trk_distance = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1134">:1134</a> _trk_distance = trk_vtx_v.Mag();</td></tr>
<tr><td>trk_distance_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L838">:838</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_end_spacepoints_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L873">:873</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_end_x/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L122">:122</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L209">:209</a> _trk_end_x = trk_ptr-&gt;End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L218">:218</a> if ( (_trk_end_x &lt; -10)   || (_trk_end_x &gt; 270)   ) { nbad += 1; continue; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L257">:257</a> _trk_end_x_acpt = _trk_end_x;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:126</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L215">:215</a> _trk_end_x = trk_ptr-&gt;End().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L225">:225</a> if ( (_trk_end_x &lt; -10)   || (_trk_end_x &gt; 270)   ) { nbad += 1; continue; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L292">:292</a> _trk_end_x_mucs = _trk_end_x;</td></tr>
<tr><td>trk_end_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L855">:855</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L693">:693</a> _trk_end_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1144">:1144</a> _trk_end_x = trk-&gt;End().X();</td></tr>
<tr><td>trk_end_x_acpt/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L137">:137</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L257">:257</a> _trk_end_x_acpt = _trk_end_x;</td></tr>
<tr><td>trk_end_x_mucs/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L144">:144</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L292">:292</a> _trk_end_x_mucs = _trk_end_x;</td></tr>
<tr><td>trk_end_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L830">:830</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_end_y/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L123">:123</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L210">:210</a> _trk_end_y = trk_ptr-&gt;End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L259">:259</a> _trk_end_y_acpt = _trk_end_y;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:127</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L216">:216</a> _trk_end_y = trk_ptr-&gt;End().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L294">:294</a> _trk_end_y_mucs = _trk_end_y;</td></tr>
<tr><td>trk_end_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L856">:856</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L694">:694</a> _trk_end_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1145">:1145</a> _trk_end_y = trk-&gt;End().Y();</td></tr>
<tr><td>trk_end_y_acpt/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L138">:138</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L259">:259</a> _trk_end_y_acpt = _trk_end_y;</td></tr>
<tr><td>trk_end_y_mucs/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L145">:145</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L294">:294</a> _trk_end_y_mucs = _trk_end_y;</td></tr>
<tr><td>trk_end_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L831">:831</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_end_z/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L124">:124</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L211">:211</a> _trk_end_z = trk_ptr-&gt;End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L261">:261</a> _trk_end_z_acpt = _trk_end_z;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:128</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L217">:217</a> _trk_end_z = trk_ptr-&gt;End().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L296">:296</a> _trk_end_z_mucs = _trk_end_z;</td></tr>
<tr><td>trk_end_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L857">:857</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L695">:695</a> _trk_end_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1146">:1146</a> _trk_end_z = trk-&gt;End().Z();</td></tr>
<tr><td>trk_end_z_acpt/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L139">:139</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L261">:261</a> _trk_end_z_acpt = _trk_end_z;</td></tr>
<tr><td>trk_end_z_mucs/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L146">:146</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L296">:296</a> _trk_end_z_mucs = _trk_end_z;</td></tr>
<tr><td>trk_end_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L832">:832</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_energy/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1745">:1745</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L194">:194</a> float _trk_energy;          /**&lt; Energy of the longest track assuming it&#x27;s a proton and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1199">:1199</a> _trk_energy = energy_proton;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1440">:1440</a> _trk_energy = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:980</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L156">:156</a> float _trk_energy;  /**&lt; Energy of the longest track assuming it&#x27;s a proton and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L749">:749</a> _trk_energy = energy_proton;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L832">:832</a> _trk_energy = 0;</td></tr>
<tr><td rowspan=2>trk_energy_hits_tot/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1797">:1797</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L341">:341</a> float _trk_energy_hits_tot; /**&lt; Sum of the energy of the tracks obtained with the deposited charge */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1084">:1084</a> _trk_energy_hits_tot += 1.01 * hit-&gt;Integral() * 238 * 23.6e-6 / 0.6 / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1619">:1619</a> _trk_energy_hits_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1009</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L217">:217</a> float _trk_energy_hits_tot; /**&lt; Sum of the energy of the tracks obtained with the deposited charge */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L672">:672</a> _trk_energy_hits_tot += 1.01 * hit-&gt;Integral() * 238 * 23.6e-6 / 0.6 / 1000;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L915">:915</a> _trk_energy_hits_tot = 0;</td></tr>
<tr><td rowspan=2>trk_energy_muon/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1747">:1747</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L196">:196</a> float _trk_energy_muon;     /**&lt; Energy of the longest track assuming it&#x27;s a muon and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1201">:1201</a> _trk_energy_muon = energy_muon;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1442">:1442</a> _trk_energy_muon = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:981</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L157">:157</a> float _trk_energy_muon;  /**&lt; Energy of the longest track assuming it&#x27;s a muon and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L750">:750</a> _trk_energy_muon = energy_muon;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L833">:833</a> _trk_energy_muon = 0;</td></tr>
<tr><td>trk_energy_muon/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L895">:895</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L735">:735</a> _trk_energy_muon = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1125">:1125</a> _trk_energy_muon = std::sqrt(std::pow(_trk_mcs_muon_mom, 2) + std::pow(muon-&gt;Mass(), 2)) - muon-&gt;Mass();</td></tr>
<tr><td>trk_energy_muon_mcs/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1749">:1749</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L198">:198</a> float _trk_energy_muon_mcs; /**&lt; Energy of the longest track assuming it&#x27;s a muon and using MCS */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1203">:1203</a> _trk_energy_muon_mcs = std::sqrt(std::pow(mcsfitter.fitMcs(trk-&gt;Trajectory(), muon-&gt;PdgCode()).bestMomentum(), 2) + std::pow(muon-&gt;Mass(), 2)) - muon-&gt;Mass();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1444">:1444</a> _trk_energy_muon_mcs = 0;</td></tr>
<tr><td>trk_energy_muon_sce/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1748">:1748</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L197">:197</a> //float _trk_energy_muon_sce; /**&lt; Energy of the longest track assuming it&#x27;s a muon and using stopping power in LAr (with SCE corrections) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1202">:1202</a> //_trk_energy_muon_sce = energy_muon_sce;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1443">:1443</a> //_trk_energy_muon_sce = 0;</td></tr>
<tr><td rowspan=2>trk_energy_muon_tot/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1751">:1751</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L200">:200</a> float _trk_energy_muon_tot; /**&lt; Sum of the track energies assuming they are muons and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1112">:1112</a> _trk_energy_muon_tot += energy_muon;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1446">:1446</a> _trk_energy_muon_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:983</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L159">:159</a> float _trk_energy_muon_tot;  /**&lt; Sum of the track energies assuming they are muons and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L694">:694</a> _trk_energy_muon_tot += energy_muon;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L835">:835</a> _trk_energy_muon_tot = 0;</td></tr>
<tr><td>trk_energy_muon_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L846">:846</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_energy_proton/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L894">:894</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L734">:734</a> _trk_energy_proton = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1124">:1124</a> _trk_energy_proton = std::sqrt(std::pow(_trkmom.GetTrackMomentum(searchingfornues::GetSCECorrTrackLength(trk), 2212), 2) + std::pow(proton-&gt;Mass(), 2)) - proton-&gt;Mass();</td></tr>
<tr><td>trk_energy_proton_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L845">:845</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_energy_sce/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1746">:1746</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L195">:195</a> //float _trk_energy_sce;      /**&lt; Energy of the longest track assuming it&#x27;s a proton and using stopping power in LAr (with SCE corrections) */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1200">:1200</a> //_trk_energy_sce = energy_proton_sce;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1441">:1441</a> //_trk_energy_sce = 0;</td></tr>
<tr><td rowspan=2>trk_energy_tot/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1750">:1750</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L199">:199</a> float _trk_energy_tot;      /**&lt; Sum of the track energies assuming they are protons and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1104">:1104</a> _trk_energy_tot += energy_proton;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1445">:1445</a> _trk_energy_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:982</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L158">:158</a> float _trk_energy_tot;  /**&lt; Sum of the track energies assuming they are protons and using stopping power in LAr */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L690">:690</a> _trk_energy_tot += energy_proton;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L834">:834</a> _trk_energy_tot = 0;</td></tr>
<tr><td>trk_hits_2nd/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1780">:1780</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L140">:140</a> unsigned int _trk_hits_2nd;        /**&lt; Number of hits of the 2nd leading track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1144">:1144</a> _trk_hits_2nd = _trk_hits_max;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1152">:1152</a> _trk_hits_2nd = trk_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1408">:1408</a> _trk_hits_2nd = 0;</td></tr>
<tr><td>trk_hits_3rd/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1782">:1782</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L141">:141</a> unsigned int _trk_hits_3rd;        /**&lt; Number of hits of the 3rd leading track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1141">:1141</a> _trk_hits_3rd = _trk_hits_2nd;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1149">:1149</a> _trk_hits_3rd = _trk_hits_2nd;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1159">:1159</a> _trk_hits_3rd = trk_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1410">:1410</a> _trk_hits_3rd = 0;</td></tr>
<tr><td rowspan=2>trk_hits_max/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1772">:1772</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L139">:139</a> unsigned int _trk_hits_max;        /**&lt; Number of hits of the leading track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1206">:1206</a> _trk_hits_max = trk_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1406">:1406</a> _trk_hits_max = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1004</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L112">:112</a> unsigned int _trk_hits_max; /**&lt; Number of hits of the leading track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L752">:752</a> _trk_hits_max = trk_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L809">:809</a> _trk_hits_max = 0;</td></tr>
<tr><td rowspan=2>trk_hits_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1817">:1817</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L143">:143</a> unsigned int _trk_hits_tot;        /**&lt; Total number of track hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1107">:1107</a> _trk_hits_tot += trk_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1448">:1448</a> _trk_hits_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1016</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L114">:114</a> unsigned int _trk_hits_tot; /**&lt; Total number of track hits */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L691">:691</a> _trk_hits_tot += trk_hits;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L837">:837</a> _trk_hits_tot = 0;</td></tr>
<tr><td rowspan=2>trk_hits_u_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1819">:1819</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L146">:146</a> unsigned int _trk_hits_u_tot;      /**&lt; Total number of track hits on the U plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1088">:1088</a> _trk_hits_u_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1450">:1450</a> _trk_hits_u_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1018</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L117">:117</a> unsigned int _trk_hits_u_tot; /**&lt; Total number of track hits on the U plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L676">:676</a> _trk_hits_u_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L839">:839</a> _trk_hits_u_tot = 0;</td></tr>
<tr><td rowspan=2>trk_hits_v_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1820">:1820</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L145">:145</a> unsigned int _trk_hits_v_tot;      /**&lt; Total number of track hits on the V plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1092">:1092</a> _trk_hits_v_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1451">:1451</a> _trk_hits_v_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1019</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L116">:116</a> unsigned int _trk_hits_v_tot; /**&lt; Total number of track hits on the V plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L680">:680</a> _trk_hits_v_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L840">:840</a> _trk_hits_v_tot = 0;</td></tr>
<tr><td rowspan=2>trk_hits_y_tot/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1818">:1818</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L144">:144</a> unsigned int _trk_hits_y_tot;      /**&lt; Total number of track hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1096">:1096</a> _trk_hits_y_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1449">:1449</a> _trk_hits_y_tot = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:1017</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L115">:115</a> unsigned int _trk_hits_y_tot; /**&lt; Total number of track hits on the Y plane */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L684">:684</a> _trk_hits_y_tot += clus_hit_v.size();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L838">:838</a> _trk_hits_y_tot = 0;</td></tr>
<tr><td rowspan=2>trk_len/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1742">:1742</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L193">:193</a> float _trk_len;             /**&lt; Length of the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1198">:1198</a> _trk_len = trk-&gt;Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1439">:1439</a> _trk_len = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:977</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L155">:155</a> float _trk_len; /**&lt; Length of the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L748">:748</a> _trk_len = trk-&gt;Length();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L831">:831</a> _trk_len = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_len/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L838">:838</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L678">:678</a> _trk_len = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1129">:1129</a> _trk_len = searchingfornues::GetSCECorrTrackLength(trk);</td></tr>
<tr><td>trk_len_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L842">:842</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_llr_pid_score_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L855">:855</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L633">:633</a> _trk_llr_pid_score_v.back() = atan(_trk_llr_pid_v.back() / 100.) * 2 / 3.14159266;</td></tr>
<tr><td>trk_llr_pid_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L851">:851</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L609">:609</a> _trk_llr_pid_u_v.back() = llr_pid;</td></tr>
<tr><td>trk_llr_pid_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L854">:854</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L631">:631</a> _trk_llr_pid_v.back() += llr_pid;</td></tr>
<tr><td>trk_llr_pid_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L852">:852</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L617">:617</a> _trk_llr_pid_v_v.back() = llr_pid;</td></tr>
<tr><td>trk_llr_pid_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L853">:853</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L625">:625</a> _trk_llr_pid_y_v.back() = llr_pid;</td></tr>
<tr><td>trk_mcs_muon_mom/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L892">:892</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L732">:732</a> _trk_mcs_muon_mom = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1122">:1122</a> _trk_mcs_muon_mom = _mcsfitter.fitMcs(trk-&gt;Trajectory(), 13).bestMomentum();</td></tr>
<tr><td>trk_mcs_muon_mom_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L843">:843</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_nhits_u_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L865">:865</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L611">:611</a> _trk_nhits_u_v.back() = trk_nhits;</td></tr>
<tr><td>trk_nhits_v_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L866">:866</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L619">:619</a> _trk_nhits_v_v.back() = trk_nhits;</td></tr>
<tr><td>trk_nhits_y_v ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L867">:867</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L627">:627</a> _trk_nhits_y_v.back() = trk_nhits;</td></tr>
<tr><td rowspan=2>trk_pfp_id/i</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1628">:1628</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L205">:205</a> size_t _trk_pfp_id;         /**&lt; Index of the longest track in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1204">:1204</a> _trk_pfp_id = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1400">:1400</a> _trk_pfp_id = 0;</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:923</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L163">:163</a> size_t _trk_pfp_id; /**&lt; Index of the longest track in the PFParticle vector */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L751">:751</a> _trk_pfp_id = i_pfp;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L807">:807</a> _trk_pfp_id = 0;</td></tr>
<tr><td>trk_pfp_id_v ("std::vector< size_t >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L817">:817</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_phi/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1744">:1744</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L203">:203</a> float _trk_phi;             /**&lt; Reconstructed phi angle for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1210">:1210</a> _trk_phi = trk-&gt;Phi();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1499">:1499</a> _trk_phi = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:979</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L162">:162</a> float _trk_phi; /**&lt; Reconstructed phi angle for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L754">:754</a> _trk_phi = trk-&gt;Phi();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L873">:873</a> _trk_phi = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_phi/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L837">:837</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L677">:677</a> _trk_phi = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1128">:1128</a> _trk_phi = trk-&gt;Phi();</td></tr>
<tr><td>trk_phi_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L840">:840</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chika_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L867">:867</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L714">:714</a> _trk_pid_chika_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1101">:1101</a> _trk_pid_chika_u = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 321, 0);</td></tr>
<tr><td>trk_pid_chika_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L798">:798</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chika_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L782">:782</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chika_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L876">:876</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L723">:723</a> _trk_pid_chika_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1113">:1113</a> _trk_pid_chika_v = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 321, 1);</td></tr>
<tr><td>trk_pid_chika_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L814">:814</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chika_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L885">:885</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L705">:705</a> _trk_pid_chika_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1089">:1089</a> _trk_pid_chika_y = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 321, 2);</td></tr>
<tr><td>trk_pid_chimu_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L869">:869</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L716">:716</a> _trk_pid_chimu_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1099">:1099</a> _trk_pid_chimu_u = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 13, 0);</td></tr>
<tr><td>trk_pid_chimu_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L799">:799</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chimu_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L783">:783</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chimu_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L878">:878</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L725">:725</a> _trk_pid_chimu_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1111">:1111</a> _trk_pid_chimu_v = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 13, 1);</td></tr>
<tr><td>trk_pid_chimu_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L815">:815</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chimu_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L887">:887</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L707">:707</a> _trk_pid_chimu_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1087">:1087</a> _trk_pid_chimu_y = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 13, 2);</td></tr>
<tr><td>trk_pid_chipi_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L868">:868</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L715">:715</a> _trk_pid_chipi_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1100">:1100</a> _trk_pid_chipi_u = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 211, 0);</td></tr>
<tr><td>trk_pid_chipi_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L797">:797</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chipi_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L781">:781</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chipi_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L877">:877</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L724">:724</a> _trk_pid_chipi_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1112">:1112</a> _trk_pid_chipi_v = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 211, 1);</td></tr>
<tr><td>trk_pid_chipi_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L813">:813</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chipi_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L886">:886</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L706">:706</a> _trk_pid_chipi_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1088">:1088</a> _trk_pid_chipi_y = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 211, 2);</td></tr>
<tr><td>trk_pid_chipr_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L866">:866</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L713">:713</a> _trk_pid_chipr_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1098">:1098</a> _trk_pid_chipr_u = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 2212, 0);</td></tr>
<tr><td>trk_pid_chipr_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L796">:796</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chipr_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L780">:780</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chipr_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L875">:875</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L722">:722</a> _trk_pid_chipr_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1110">:1110</a> _trk_pid_chipr_v = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 2212, 1);</td></tr>
<tr><td>trk_pid_chipr_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L812">:812</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pid_chipr_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L884">:884</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L704">:704</a> _trk_pid_chipr_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1086">:1086</a> _trk_pid_chipr_y = searchingfornues::PID(pidpxy_v[0], &quot;Chi2&quot;, anab::kGOF, anab::kForward, 2212, 2);</td></tr>
<tr><td rowspan=2>trk_pida/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1765">:1765</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L227">:227</a> float _trk_pida;  /**&lt; PIDA score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1230">:1230</a> _trk_pida = searchingfornues::PID(pidpxy_v[0], &quot;PIDA_median&quot;, anab::kPIDA, anab::kForward, 0, 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1474">:1474</a> _trk_pida = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:997</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L180">:180</a> float _trk_pida; /**&lt; PIDA score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L774">:774</a> _trk_pida = searchingfornues::PID(pidpxy_v[0], &quot;PIDA_median&quot;, anab::kPIDA, anab::kForward, 0, 2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L860">:860</a> _trk_pida = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_pida_u/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L870">:870</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L717">:717</a> _trk_pida_u = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1102">:1102</a> _trk_pida_u = searchingfornues::PID(pidpxy_v[0], &quot;PIDA_mean&quot;, anab::kPIDA, anab::kForward, 0, 0);</td></tr>
<tr><td>trk_pida_u_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L795">:795</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pida_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L779">:779</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pida_v/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L879">:879</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L726">:726</a> _trk_pida_v = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1114">:1114</a> _trk_pida_v = searchingfornues::PID(pidpxy_v[0], &quot;PIDA_mean&quot;, anab::kPIDA, anab::kForward, 0, 1);</td></tr>
<tr><td>trk_pida_v_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L811">:811</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_pida_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L888">:888</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L708">:708</a> _trk_pida_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1090">:1090</a> _trk_pida_y = searchingfornues::PID(pidpxy_v[0], &quot;PIDA_mean&quot;, anab::kPIDA, anab::kForward, 0, 2);</td></tr>
<tr><td>trk_range_muon_mom/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L893">:893</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L733">:733</a> _trk_range_muon_mom = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1123">:1123</a> _trk_range_muon_mom = _trkmom.GetTrackMomentum(searchingfornues::GetSCECorrTrackLength(trk), 13);</td></tr>
<tr><td>trk_range_muon_mom_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L844">:844</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_sce_end_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L859">:859</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L697">:697</a> _trk_sce_end_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1156">:1156</a> _trk_sce_end_x = _trk_end_sce[0];</td></tr>
<tr><td>trk_sce_end_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L834">:834</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_sce_end_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L860">:860</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L698">:698</a> _trk_sce_end_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1157">:1157</a> _trk_sce_end_y = _trk_end_sce[1];</td></tr>
<tr><td>trk_sce_end_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L835">:835</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_sce_end_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L861">:861</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L699">:699</a> _trk_sce_end_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1158">:1158</a> _trk_sce_end_z = _trk_end_sce[2];</td></tr>
<tr><td>trk_sce_end_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L836">:836</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_sce_start_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L851">:851</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L689">:689</a> _trk_sce_start_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1150">:1150</a> _trk_sce_start_x = _trk_start_sce[0];</td></tr>
<tr><td>trk_sce_start_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L826">:826</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_sce_start_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L852">:852</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L690">:690</a> _trk_sce_start_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1151">:1151</a> _trk_sce_start_y = _trk_start_sce[1];</td></tr>
<tr><td>trk_sce_start_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L827">:827</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_sce_start_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L853">:853</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L691">:691</a> _trk_sce_start_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1152">:1152</a> _trk_sce_start_z = _trk_start_sce[2];</td></tr>
<tr><td>trk_sce_start_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L828">:828</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_score/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1753">:1753</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L228">:228</a> float _trk_score; /**&lt; Pandora track score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1232">:1232</a> _trk_score = trkshrscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1475">:1475</a> _trk_score = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:985</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L181">:181</a> float _trk_score; /**&lt; Pandora track score for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L776">:776</a> _trk_score = trkshrscore;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L861">:861</a> _trk_score = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_score/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L834">:834</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L674">:674</a> _trk_score = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L973">:973</a> _trk_score = searchingfornues::GetTrackShowerScore(pfp);</td></tr>
<tr><td>trk_score_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1158">:1158</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_start_x/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L119">:119</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L206">:206</a> _trk_start_x = trk_ptr-&gt;Vertex().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L216">:216</a> if ( (_trk_start_x &lt; -10) || (_trk_start_x &gt; 270) ) { nbad += 1; continue; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L258">:258</a> _trk_start_x_acpt = _trk_start_x;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:123</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L212">:212</a> _trk_start_x = trk_ptr-&gt;Vertex().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L223">:223</a> if ( (_trk_start_x &lt; -10) || (_trk_start_x &gt; 270) ) { nbad += 1; continue; }<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L293">:293</a> _trk_start_x_mucs = _trk_start_x;</td></tr>
<tr><td>trk_start_x/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L847">:847</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L685">:685</a> _trk_start_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1140">:1140</a> _trk_start_x = trk-&gt;Start().X();</td></tr>
<tr><td>trk_start_x_acpt/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L134">:134</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L258">:258</a> _trk_start_x_acpt = _trk_start_x;</td></tr>
<tr><td>trk_start_x_mucs/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L141">:141</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L293">:293</a> _trk_start_x_mucs = _trk_start_x;</td></tr>
<tr><td>trk_start_x_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L822">:822</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_start_y/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L120">:120</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L207">:207</a> _trk_start_y = trk_ptr-&gt;Vertex().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L260">:260</a> _trk_start_y_acpt = _trk_start_y;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:124</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L213">:213</a> _trk_start_y = trk_ptr-&gt;Vertex().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L295">:295</a> _trk_start_y_mucs = _trk_start_y;</td></tr>
<tr><td>trk_start_y/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L848">:848</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L686">:686</a> _trk_start_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1141">:1141</a> _trk_start_y = trk-&gt;Start().Y();</td></tr>
<tr><td>trk_start_y_acpt/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L135">:135</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L260">:260</a> _trk_start_y_acpt = _trk_start_y;</td></tr>
<tr><td>trk_start_y_mucs/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L142">:142</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L295">:295</a> _trk_start_y_mucs = _trk_start_y;</td></tr>
<tr><td>trk_start_y_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L823">:823</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_start_z/F</td>
<td>flashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L121">:121</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L208">:208</a> _trk_start_z = trk_ptr-&gt;Vertex().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L262">:262</a> _trk_start_z_acpt = _trk_start_z;</td></tr>
<tr><td>flashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc:125</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L214">:214</a> _trk_start_z = trk_ptr-&gt;Vertex().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L297">:297</a> _trk_start_z_mucs = _trk_start_z;</td></tr>
<tr><td>trk_start_z/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L849">:849</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L687">:687</a> _trk_start_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1142">:1142</a> _trk_start_z = trk-&gt;Start().Z();</td></tr>
<tr><td>trk_start_z_acpt/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/ACPTTrigFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L136">:136</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/ACPTTrigFlashMatch_module.cc#L262">:262</a> _trk_start_z_acpt = _trk_start_z;</td></tr>
<tr><td>trk_start_z_mucs/F</td>
<td>evtflashmatch</td>
<td>FlashMatching/MuCSFlashMatch_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L143">:143</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/MuCSFlashMatch_module.cc#L297">:297</a> _trk_start_z_mucs = _trk_start_z;</td></tr>
<tr><td>trk_start_z_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L824">:824</a></td>
<td></td>
<td></td></tr>
<tr><td rowspan=2>trk_theta/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1743">:1743</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L202">:202</a> float _trk_theta;           /**&lt; Reconstructed theta angle for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1209">:1209</a> _trk_theta = trk-&gt;Theta();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1498">:1498</a> _trk_theta = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/SelectionTools/NuMuSelection_tool.cc:978</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L161">:161</a> float _trk_theta; /**&lt; Reconstructed theta angle for the longest track */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L753">:753</a> _trk_theta = trk-&gt;Theta();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/NuMuSelection_tool.cc#L872">:872</a> _trk_theta = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trk_theta/f</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L836">:836</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L676">:676</a> _trk_theta = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L1127">:1127</a> _trk_theta = trk-&gt;Theta();</td></tr>
<tr><td>trk_theta_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L839">:839</a></td>
<td></td>
<td></td></tr>
<tr><td>trk_trunk_dEdx_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L857">:857</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L612">:612</a> _trk_trunk_dEdx_u_v.back() = trk_trunk_dEdx;</td></tr>
<tr><td>trk_trunk_dEdx_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L858">:858</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L620">:620</a> _trk_trunk_dEdx_v_v.back() = trk_trunk_dEdx;</td></tr>
<tr><td>trk_trunk_dEdx_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L859">:859</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L628">:628</a> _trk_trunk_dEdx_y_v.back() = trk_trunk_dEdx;</td></tr>
<tr><td>trk_trunk_rr_dEdx_u_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L861">:861</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L613">:613</a> _trk_trunk_rr_dEdx_u_v.back() = trk_trunk_rr_dEdx;</td></tr>
<tr><td>trk_trunk_rr_dEdx_v_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L862">:862</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L621">:621</a> _trk_trunk_rr_dEdx_v_v.back() = trk_trunk_rr_dEdx;</td></tr>
<tr><td>trk_trunk_rr_dEdx_y_v ("std::vector<float>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/TrackAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L863">:863</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/TrackAnalysis_tool.cc#L629">:629</a> _trk_trunk_rr_dEdx_y_v.back() = trk_trunk_rr_dEdx;</td></tr>
<tr><td>trkpid/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/BDT_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L426">:426</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L305">:305</a> if ( ((*trk_id)-1) &lt; trk_ilen ) _trkpid = (**trk_llr_pid_score_v)[(*trk_id)-1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/BDT_tool.cc#L445">:445</a> _trkpid        = 9999.;</td></tr>
<tr><td>trkshrdist/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L177">:177</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L318">:318</a> _trkshrdist = TrkShrDist;</td></tr>
<tr><td>trkshrdot/F</td>
<td>_tree</td>
<td>ShowerReco/ProtonHitPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L178">:178</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ProtonHitPurity_module.cc#L319">:319</a> _trkshrdot  = TrkShrDot;</td></tr>
<tr><td>trkshrhitdist0/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1785">:1785</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L252">:252</a> float _trkshrhitdist0, _trkshrhitdist1, _trkshrhitdist2;  /**&lt; distance between hits of shower and track in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1348">:1348</a> _trkshrhitdist0 = trkshrhitdist_v[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1488">:1488</a> _trkshrhitdist0 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trkshrhitdist1/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1786">:1786</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L252">:252</a> float _trkshrhitdist0, _trkshrhitdist1, _trkshrhitdist2;  /**&lt; distance between hits of shower and track in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1349">:1349</a> _trkshrhitdist1 = trkshrhitdist_v[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1489">:1489</a> _trkshrhitdist1 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trkshrhitdist2/F</td>
<td>_tree</td>
<td>Selection/SelectionTools/CC0piNpSelection_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1787">:1787</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L252">:252</a> float _trkshrhitdist0, _trkshrhitdist1, _trkshrhitdist2;  /**&lt; distance between hits of shower and track in 2D on each plane based on hit-hit distances */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1350">:1350</a> _trkshrhitdist2 = trkshrhitdist_v[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/SelectionTools/CC0piNpSelection_tool.cc#L1490">:1490</a> _trkshrhitdist2 = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>trkshrscore_v ("std::vector< float >")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/MCS_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/MCS_tool.cc#L740">:740</a></td>
<td></td>
<td></td></tr>
<tr><td>true_e_visible/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1003">:1003</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1402">:1402</a> _true_e_visible = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1540">:1540</a> _true_e_visible += part.Momentum(0).E() - muon-&gt;Mass();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1556">:1556</a> _true_e_visible += part.Momentum(0).E() - electron-&gt;Mass();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1567">:1567</a> _true_e_visible += part.Momentum(0).E();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1578">:1578</a> _true_e_visible += part.Momentum(0).E() - proton-&gt;Mass();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1599">:1599</a> _true_e_visible += part.Momentum(0).E() - pion-&gt;Mass();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1609">:1609</a> _true_e_visible += part.Momentum(0).E() - particle_pdg-&gt;Mass();</td></tr>
<tr><td>true_nu_px/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1024">:1024</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L157">:157</a> float _true_nu_px, _true_nu_py, _true_nu_pz; /**&lt; True momentum components for the incoming neutrino [GeV/c] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1240">:1240</a> _true_nu_px   = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1483">:1483</a> _true_nu_px = nu.Px();</td></tr>
<tr><td>true_nu_py/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1025">:1025</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L157">:157</a> float _true_nu_px, _true_nu_py, _true_nu_pz; /**&lt; True momentum components for the incoming neutrino [GeV/c] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1241">:1241</a> _true_nu_py   = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1484">:1484</a> _true_nu_py = nu.Py();</td></tr>
<tr><td>true_nu_pz/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1026">:1026</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L157">:157</a> float _true_nu_px, _true_nu_py, _true_nu_pz; /**&lt; True momentum components for the incoming neutrino [GeV/c] */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1242">:1242</a> _true_nu_pz   = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1485">:1485</a> _true_nu_pz = nu.Pz();</td></tr>
<tr><td rowspan=2>true_nu_vtx_sce_x/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L793">:793</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L407">:407</a> _true_nu_vtx_sce_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L502">:502</a> _true_nu_vtx_sce_x = _true_nu_vtx_sce[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L512">:512</a> _true_nu_vtx_sce_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1044</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1258">:1258</a> _true_nu_vtx_sce_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1491">:1491</a> _true_nu_vtx_sce_x = _true_nu_vtx_sce[0];</td></tr>
<tr><td rowspan=2>true_nu_vtx_sce_y/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L794">:794</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L408">:408</a> _true_nu_vtx_sce_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L503">:503</a> _true_nu_vtx_sce_y = _true_nu_vtx_sce[1];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L513">:513</a> _true_nu_vtx_sce_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1045</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1259">:1259</a> _true_nu_vtx_sce_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1492">:1492</a> _true_nu_vtx_sce_y = _true_nu_vtx_sce[1];</td></tr>
<tr><td rowspan=2>true_nu_vtx_sce_z/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L795">:795</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L409">:409</a> _true_nu_vtx_sce_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L504">:504</a> _true_nu_vtx_sce_z = _true_nu_vtx_sce[2];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L514">:514</a> _true_nu_vtx_sce_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1046</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1260">:1260</a> _true_nu_vtx_sce_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1493">:1493</a> _true_nu_vtx_sce_z = _true_nu_vtx_sce[2];</td></tr>
<tr><td rowspan=2>true_nu_vtx_t/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L789">:789</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L403">:403</a> _true_nu_vtx_t = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L494">:494</a> _true_nu_vtx_t = nu.T();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L508">:508</a> _true_nu_vtx_t = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1040</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1254">:1254</a> _true_nu_vtx_t = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1477">:1477</a> _true_nu_vtx_t = nu.T();</td></tr>
<tr><td rowspan=2>true_nu_vtx_x/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L790">:790</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L404">:404</a> _true_nu_vtx_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L495">:495</a> _true_nu_vtx_x = nu.Vx();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L509">:509</a> _true_nu_vtx_x = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1041</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1255">:1255</a> _true_nu_vtx_x = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1478">:1478</a> _true_nu_vtx_x = nu.Vx();</td></tr>
<tr><td rowspan=2>true_nu_vtx_y/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L791">:791</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L405">:405</a> _true_nu_vtx_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L496">:496</a> _true_nu_vtx_y = nu.Vy();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L510">:510</a> _true_nu_vtx_y = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1042</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1256">:1256</a> _true_nu_vtx_y = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1479">:1479</a> _true_nu_vtx_y = nu.Vy();</td></tr>
<tr><td rowspan=2>true_nu_vtx_z/F</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L792">:792</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L406">:406</a> _true_nu_vtx_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L497">:497</a> _true_nu_vtx_z = nu.Vz();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L511">:511</a> _true_nu_vtx_z = std::numeric_limits&lt;float&gt;::lowest();</td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc:1043</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1257">:1257</a> _true_nu_vtx_z = std::numeric_limits&lt;float&gt;::lowest();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1480">:1480</a> _true_nu_vtx_z = nu.Vz();</td></tr>
<tr><td>true_p/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1000">:1000</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1399">:1399</a> _true_p = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1616">:1616</a> _true_p = total_p.Mag();</td></tr>
<tr><td>true_p_visible/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1001">:1001</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1400">:1400</a> _true_p_visible = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1617">:1617</a> _true_p_visible = total_p_visible.Mag();</td></tr>
<tr><td>true_pt/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L998">:998</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1397">:1397</a> _true_pt = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1614">:1614</a> _true_pt = total_p.Perp();</td></tr>
<tr><td>true_pt_visible/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L999">:999</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1398">:1398</a> _true_pt_visible = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1615">:1615</a> _true_pt_visible = total_p_visible.Perp();</td></tr>
<tr><td>truthFiducial/O</td>
<td>_tree</td>
<td>Selection/AnalysisTools/DefaultAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1038">:1038</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L191">:191</a> bool _truthFiducial;   /**&lt; is the truth information contained. Require all track start/end point in FV and showers deposit &gt; 60% of energy in TPC or deposit at least 100 MeV in TPC */</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L554">:554</a> _truthFiducial = searchingfornues::TruthContained(fFidvolXstart, fFidvolYstart, fFidvolZstart,<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/DefaultAnalysis_tool.cc#L1269">:1269</a> _truthFiducial = false;</td></tr>
<tr><td>twoshrdot/F</td>
<td>_tree</td>
<td>ShowerReco/SecondShowerPurity_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L157">:157</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L200">:200</a> _twoshrdot = 0;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L349">:349</a> _twoshrdot = ShowerDir1.Dot(ShowerDir2);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L350">:350</a> _twoshrdot /= ShowerDir1.Mag();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/SecondShowerPurity_module.cc#L351">:351</a> _twoshrdot /= ShowerDir2.Mag();</td></tr>
<tr><td>vtx_fit_pandora_is_valid/O</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L184">:184</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L160">:160</a> _vtx_fit_pandora_is_valid = track_vtx.isValid();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L199">:199</a> _vtx_fit_pandora_is_valid = false;</td></tr>
<tr><td>vtx_fit_pandora_x/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L185">:185</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L163">:163</a> _vtx_fit_pandora_x = track_vtx.position().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L200">:200</a> _vtx_fit_pandora_x = -10000;</td></tr>
<tr><td>vtx_fit_pandora_y/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L186">:186</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L164">:164</a> _vtx_fit_pandora_y = track_vtx.position().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L201">:201</a> _vtx_fit_pandora_y = -10000;</td></tr>
<tr><td>vtx_fit_pandora_z/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L187">:187</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L165">:165</a> _vtx_fit_pandora_z = track_vtx.position().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L202">:202</a> _vtx_fit_pandora_z = -10000;</td></tr>
<tr><td>vtx_fit_tkfit_is_valid/O</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L190">:190</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L171">:171</a> _vtx_fit_tkfit_is_valid = trackfit_vtx.isValid();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L205">:205</a> _vtx_fit_tkfit_is_valid = false;</td></tr>
<tr><td>vtx_fit_tkfit_x/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L191">:191</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L174">:174</a> _vtx_fit_tkfit_x = trackfit_vtx.position().X();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L206">:206</a> _vtx_fit_tkfit_x = -10000;</td></tr>
<tr><td>vtx_fit_tkfit_y/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L192">:192</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L175">:175</a> _vtx_fit_tkfit_y = trackfit_vtx.position().Y();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L207">:207</a> _vtx_fit_tkfit_y = -10000;</td></tr>
<tr><td>vtx_fit_tkfit_z/f</td>
<td>_tree</td>
<td>Selection/AnalysisTools/VertexAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L193">:193</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L176">:176</a> _vtx_fit_tkfit_z = trackfit_vtx.position().Z();<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/VertexAnalysis_tool.cc#L208">:208</a> _vtx_fit_tkfit_z = -10000;</td></tr>
<tr><td rowspan=2>vtx_t/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L164">:164</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L770">:770</a> _vtx_t = nu.T();</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:82</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L122">:122</a> _vtx_t  = nu.T();</td></tr>
<tr><td rowspan=2>vtx_x/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L161">:161</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L767">:767</a> _vtx_x = nu.EndX();</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:79</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L119">:119</a> _vtx_x  = nu.EndX();</td></tr>
<tr><td rowspan=2>vtx_y/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L162">:162</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L768">:768</a> _vtx_y = nu.EndY();</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:80</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L120">:120</a> _vtx_y  = nu.EndY();</td></tr>
<tr><td rowspan=2>vtx_z/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L163">:163</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L769">:769</a> _vtx_z = nu.EndZ();</td></tr>
<tr><td>opfilter</td>
<td>Filters/CommonOpticalFilter_module.cc:81</td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Filters/CommonOpticalFilter_module.cc#L121">:121</a> _vtx_z  = nu.EndZ();</td></tr>
<tr><td>weightSpline/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L506">:506</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L311">:311</a> if(evtwgt_map.find(&quot;splines_general_Spline&quot;) != evtwgt_map.end()) _weightSpline = evtwgt_map.find(&quot;splines_general_Spline&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L318">:318</a> if(_weightSpline != -1 &amp;&amp; _weightTune != -1) _weightSplineTimesTune = _weightSpline * _weightTune;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L556">:556</a> _weightSpline = -1;</td></tr>
<tr><td>weightSplineTimesTune/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L508">:508</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L318">:318</a> if(_weightSpline != -1 &amp;&amp; _weightTune != -1) _weightSplineTimesTune = _weightSpline * _weightTune;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L558">:558</a> _weightSplineTimesTune = -1;</td></tr>
<tr><td>weightTune/F</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L507">:507</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L313">:313</a> if(evtwgt_map.find(&quot;TunedCentralValue_UBGenie&quot;) != evtwgt_map.end()) _weightTune = evtwgt_map.find(&quot;TunedCentralValue_UBGenie&quot;)-&gt;second[0];<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L318">:318</a> if(_weightSpline != -1 &amp;&amp; _weightTune != -1) _weightSplineTimesTune = _weightSpline * _weightTune;<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L557">:557</a> _weightTune = -1;</td></tr>
<tr><td rowspan=2>weights ("std::map<std::string, std::vector<double>>")</td>
<td>EventWeights</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L495">:495</a></td>
<td></td>
<td></td></tr>
<tr><td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc:500</td>
<td></td>
<td></td></tr>
<tr><td>weightsFlux ("std::vector<unsigned short>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L501">:501</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L447">:447</a> _vecWeightFlux = std::vector&lt;unsigned short&gt;(_vecWeightFluxD.size(), 1);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L453">:453</a> _vecWeightFlux[i] = wshort;</td></tr>
<tr><td>weightsGenie ("std::vector<unsigned short>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L502">:502</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L156">:156</a> _vecWeightsGenie  = std::vector&lt;unsigned short&gt;(_GenieAllUniverses,1);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L456">:456</a> _vecWeightsGenie = std::vector&lt;unsigned short&gt;(_vecWeightsGenieD.size(), 1);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L462">:462</a> _vecWeightsGenie[i] = wshort;</td></tr>
<tr><td>weightsGenieDn ("std::vector<unsigned short>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L540">:540</a></td>
<td></td>
<td></td></tr>
<tr><td>weightsGenieUp ("std::vector<unsigned short>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L539">:539</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L77">:77</a> std::vector&lt;unsigned short&gt; _vecWeightsGenieUp;//new check please FIXME</td>
<td></td></tr>
<tr><td>weightsGenie_nam ("std::vector<int>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L504">:504</a></td>
<td></td>
<td></td></tr>
<tr><td>weightsGenie_vec ("std::vector<double>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L503">:503</a></td>
<td></td>
<td></td></tr>
<tr><td>weightsPPFX ("std::vector<unsigned short>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L510">:510</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L160">:160</a> _vecWeightsPPFX  = std::vector&lt;unsigned short&gt;(600,1);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L475">:475</a> {	_vecWeightsPPFX = std::vector&lt;unsigned short&gt;(_vecWeightsPPFXD.size(), 1);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L481">:481</a> _vecWeightsPPFX[i] = wshort;</td></tr>
<tr><td>weightsReint ("std::vector<unsigned short>")</td>
<td>_tree</td>
<td>Selection/AnalysisTools/EventWeightTree_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L505">:505</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L465">:465</a> _vecWeightsReint = std::vector&lt;unsigned short&gt;(_vecWeightsReintD.size(), 1);<br/>
<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/EventWeightTree_tool.cc#L471">:471</a> _vecWeightsReint[i] = wshort;</td></tr>
<tr><td>width (object)</td>
<td>_tree</td>
<td>Selection/AnalysisTools/PMTNoise_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/PMTNoise_tool.cc#L395">:395</a></td>
<td></td>
<td></td></tr>
<tr><td>widthY/F</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L328">:328</a></td>
<td></td>
<td></td></tr>
<tr><td>widthZ/F</td>
<td>flashes</td>
<td>FlashMatching/FlashMatchingTool_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/FlashMatchingTool_tool.cc#L329">:329</a></td>
<td></td>
<td></td></tr>
<tr><td>x_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L914">:914</a></td>
<td></td>
<td></td></tr>
<tr><td>x_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L915">:915</a></td>
<td></td>
<td></td></tr>
<tr><td>x_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L916">:916</a></td>
<td></td>
<td></td></tr>
<tr><td>xe/F</td>
<td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L107">:107</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L262">:262</a> _xe = end.X();</td></tr>
<tr><td>xs/F</td>
<td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L110">:110</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L266">:266</a> _xs = vtx.X();</td></tr>
<tr><td>xsceoffset/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L182">:182</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L85">:85</a> float _xtimeoffset, _xsceoffset, _ysceoffset, _zsceoffset; // offsets for generation time and SCE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L192">:192</a> _xsceoffset = _ysceoffset = _zsceoffset = 0;</td></tr>
<tr><td>xtimeoffset/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L181">:181</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L85">:85</a> float _xtimeoffset, _xsceoffset, _ysceoffset, _zsceoffset; // offsets for generation time and SCE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L191">:191</a> _xtimeoffset = 0;</td></tr>
<tr><td>y_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L918">:918</a></td>
<td></td>
<td></td></tr>
<tr><td>y_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L919">:919</a></td>
<td></td>
<td></td></tr>
<tr><td>y_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L920">:920</a></td>
<td></td>
<td></td></tr>
<tr><td>ye/F</td>
<td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L108">:108</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L263">:263</a> _ye = end.Y();</td></tr>
<tr><td>ys/F</td>
<td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L111">:111</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L267">:267</a> _ys = vtx.Y();</td></tr>
<tr><td>ysceoffset/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L183">:183</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L85">:85</a> float _xtimeoffset, _xsceoffset, _ysceoffset, _zsceoffset; // offsets for generation time and SCE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L192">:192</a> _xsceoffset = _ysceoffset = _zsceoffset = 0;</td></tr>
<tr><td>z_u ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L922">:922</a></td>
<td></td>
<td></td></tr>
<tr><td>z_v ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L923">:923</a></td>
<td></td>
<td></td></tr>
<tr><td>z_y ("std::vector<float>")</td>
<td>CalorimetryAnalyzer</td>
<td>Selection/AnalysisTools/CalorimetryAnalysis_tool.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/Selection/AnalysisTools/CalorimetryAnalysis_tool.cc#L924">:924</a></td>
<td></td>
<td></td></tr>
<tr><td>ze/F</td>
<td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L109">:109</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L264">:264</a> _ze = end.Z();</td></tr>
<tr><td>zs/F</td>
<td>flashmatch</td>
<td>FlashMatching/CosmicRejection_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L112">:112</a></td>
<td></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/FlashMatching/CosmicRejection_module.cc#L268">:268</a> _zs = vtx.Z();</td></tr>
<tr><td>zsceoffset/F</td>
<td>ShowerMerging</td>
<td>ShowerReco/ShowerMerger_module.cc<a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L184">:184</a></td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L85">:85</a> float _xtimeoffset, _xsceoffset, _ysceoffset, _zsceoffset; // offsets for generation time and SCE</td>
<td><a href="https://github.com/ubneutrinos/searchingfornues/blob/v30genie/ShowerReco/ShowerMerger_module.cc#L192">:192</a> _xsceoffset = _ysceoffset = _zsceoffset = 0;</td></tr>
</table>
