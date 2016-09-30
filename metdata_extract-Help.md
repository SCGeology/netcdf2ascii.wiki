<h2><span class="gpsubtitle">1) Split Band Rasters</span></h2>
<h2 class="gp" xmlns="" xmlns:esri="http://www.esri.com/metadata/" xmlns:msxsl="urn:schemas-microsoft-com:xslt">Summary</h2>
<div class="gpItemInfo" xmlns="" xmlns:esri="http://www.esri.com/metadata/" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
    <p>
        <DIV STYLE="text-align:Left;">
            <DIV>
                <DIV>
                    <P>
                        <SPAN>Converts metdata files into individual rasters representing a single day. This is done by making a NetCDF layer, and saving individual bands (each band is a julian day) to rasters. The results are used in the second tool, To ASCII Grid, that converts the rasters to ASCII files that are formatted for use in the recharge model. </SPAN>
                    </P>
                </DIV>
            </DIV>
        </DIV>
    </p>
    <br />
</div>
<h2 class="gp" xmlns="" xmlns:esri="http://www.esri.com/metadata/" xmlns:msxsl="urn:schemas-microsoft-com:xslt">Usage</h2>
<div class="gpItemInfo" xmlns="" xmlns:esri="http://www.esri.com/metadata/" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
    <p>
        <DIV STYLE="text-align:Left;">
            <DIV>
                <DIV>
                    <P>
                        <SPAN>Used for processing metdata files for SC groundwater recharge modeling project.</SPAN>
                    </P>
                </DIV>
            </DIV>
        </DIV>
    </p>
    <br />
</div>
<h2 class="gp" xmlns="" xmlns:esri="http://www.esri.com/metadata/" xmlns:msxsl="urn:schemas-microsoft-com:xslt">Syntax</h2>
<div xmlns="" xmlns:esri="http://www.esri.com/metadata/" xmlns:msxsl="urn:schemas-microsoft-com:xslt">
    <p style="margin-top: -1.2em">SplitBandRasters (Folder_of_MetData_Files, Root_Folder__where_to_save_results_, Variables_to_Run, Clipping_Polygon, Snap_Raster, Julian_Days)
        <br />
        <br />
    </p>
    <table width="100%" border="0" cellpadding="5">
        <tbody>
            <tr>
                <th width="30%"><b>Parameter</b></th>
                <th width="50%"><b>Explanation</b></th>
                <th width="20%"><b>Data Type</b></th>
            </tr>
            <tr>
                <td class="info">Folder_of_MetData_Files</td>
                <td class="info" align="left"><span style="font-weight: bold">Dialog Reference</span>
                    <br />
                    <DIV STYLE="text-align:Left;">
                        <DIV>
                            <P>
                                <SPAN>The folder that has the metdata files. There should be no subfolders. Accepts file extension .nc and .nc4</SPAN>
                            </P>
                        </DIV>
                    </DIV>
                    <p><span class="noContent">There is no python reference for this parameter.</span></p>
                </td>
                <td class="info" align="left">Folder</td>
            </tr>
            <tr>
                <td class="info">Root_Folder__where_to_save_results_</td>
                <td class="info" align="left"><span style="font-weight: bold">Dialog Reference</span>
                    <br />
                    <DIV STYLE="text-align:Left;">
                        <DIV>
                            <DIV>
                                <P>
                                    <SPAN>This is the folder where the results will be saved. The script will create subfolders for the processed rasters, in a scheme illustrated below. </SPAN>
                                </P>
                                <P>
                                    <SPAN STYLE="font-size:10pt">Output Folder</SPAN>
                                </P>
                                <UL>
                                    <LI>
                                        <P>
                                            <SPAN STYLE="font-size:10pt">2010</SPAN>
                                        </P>
                                        <UL>
                                            <LI>
                                                <P>
                                                    <SPAN STYLE="font-size:10pt">prcp</SPAN>
                                                </P>
                                            </LI>
                                            <LI>
                                                <P>
                                                    <SPAN STYLE="font-size:10pt">tmax</SPAN>
                                                </P>
                                            </LI>
                                            <LI>
                                                <P>
                                                    <SPAN STYLE="font-size:10pt">tmin</SPAN>
                                                </P>
                                            </LI>
                                        </UL>
                                    </LI>
                                    <LI>
                                        <P>
                                            <SPAN STYLE="font-size:10pt">2011</SPAN>
                                        </P>
                                        <UL>
                                            <LI>
                                                <P>
                                                    <SPAN STYLE="font-size:10pt">prcp</SPAN>
                                                </P>
                                            </LI>
                                            <LI>
                                                <P>
                                                    <SPAN STYLE="font-size:10pt">tmax</SPAN>
                                                </P>
                                            </LI>
                                            <LI>
                                                <P>
                                                    <SPAN STYLE="font-size:10pt">tmin</SPAN>
                                                </P>
                                            </LI>
                                        </UL>
                                    </LI>
                                </UL>
                                <P>
                                    <SPAN />
                                </P>
                            </DIV>
                        </DIV>
                    </DIV>
                    <p><span class="noContent">There is no python reference for this parameter.</span></p>
                </td>
                <td class="info" align="left">Folder</td>
            </tr>
            <tr>
                <td class="info">Variables_to_Run</td>
                <td class="info" align="left"><span style="font-weight: bold">Dialog Reference</span>
                    <br />
                    <DIV STYLE="text-align:Left;">
                        <DIV>
                            <DIV>
                                <P>
                                    <SPAN>Choose which variables you would like to process. Only metdata files that match these checked variables will be processed.</SPAN>
                                </P>
                            </DIV>
                        </DIV>
                    </DIV>
                    <p><span class="noContent">There is no python reference for this parameter.</span></p>
                </td>
                <td class="info" align="left">Multiple Value</td>
            </tr>
            <tr>
                <td class="info">Clipping_Polygon</td>
                <td class="info" align="left"><span style="font-weight: bold">Dialog Reference</span>
                    <br />
                    <DIV STYLE="text-align:Left;">
                        <DIV>
                            <DIV>
                                <P>
                                    <SPAN>Choose the polygon used to clip the daymet files. </SPAN>
                                    <SPAN STYLE="font-weight:bold;">This file also sets the Coordinate System of the output rasters, so be sure it is in the CRS that you want for your output. </SPAN>
                                </P>
                            </DIV>
                        </DIV>
                    </DIV>
                    <p><span class="noContent">There is no python reference for this parameter.</span></p>
                </td>
                <td class="info" align="left">Shapefile</td>
            </tr>
            <tr>
                <td class="info">Snap_Raster</td>
                <td class="info" align="left"><span style="font-weight: bold">Dialog Reference</span>
                    <br />
                    <DIV STYLE="text-align:Left;">
                        <DIV>
                            <DIV>
                                <P>
                                    <SPAN>Choose a raster to apply to the Snap Raster Environment. This raster will will be used to properly </SPAN>
                                    <SPAN STYLE="font-weight:bold;">align the rasters </SPAN>
                                    <SPAN>and resample the daymet data </SPAN>
                                    <SPAN STYLE="font-weight:bold;">cell size</SPAN>
                                    <SPAN>. </SPAN>
                                </P>
                            </DIV>
                        </DIV>
                    </DIV>
                    <p><span class="noContent">There is no python reference for this parameter.</span></p>
                </td>
                <td class="info" align="left">Raster Dataset</td>
            </tr>
            <tr>
                <td class="info">Julian_Days</td>
                <td class="info" align="left"><span style="font-weight: bold">Dialog Reference</span>
                    <br />
                    <DIV STYLE="text-align:Left;">
                        <DIV>
                            <DIV>
                                <P>
                                    <SPAN>You can specify which days you want to process, in julian days. Default </SPAN>
                                    <SPAN STYLE="font-weight:bold;">ALL </SPAN>
                                    <SPAN>will process the entire year. </SPAN>
                                </P>
                                <P>
                                    <SPAN>Format for specifying days should be </SPAN>
                                    <SPAN STYLE="font-style:italic;">First Day </SPAN>
                                    <SPAN>- </SPAN>
                                    <SPAN STYLE="font-style:italic;">Last Day, </SPAN>
                                    <SPAN>(e.g. 0-15). </SPAN>
                                </P>
                            </DIV>
                        </DIV>
                    </DIV>
                    <p><span class="noContent">There is no python reference for this parameter.</span></p>
                </td>
                <td class="info" align="left">String</td>
            </tr>
        </tbody>
    </table>
</div>