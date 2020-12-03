<style>
.dl-col-main{
max-width: 1200px;
margin: 10px auto;background-color:#fff;
}
.dl-col-main h1{font-size:36px}
.dl-col-main p{font-size:16px;}
.list_box{width: 100%;
	height: auto;
	border-radius: 5px;}
.list_title{max-width: 1200px;margin: 0 auto;border: 1px solid #d9d9d9;
	height: auto;
	background-color: #f5f5f5;
	border-radius: 5px 5px 0px 0px;
}
.list_item img{width:100%;max-width:90px;}

.list_item{text-align: center;}



.list_item p:nth-child(1){box-shadow: 0px 0 5px #ccc;cursor: pointer;background-color: #fff;
    border: 1px solid #eee;
    border-radius: 10px;
    text-align: center;
    align-items: center;
    display: flex;
    margin: 0 auto 10px;
    width: 120px;
    height: 120px;
    justify-content: center;}
.list_item p:nth-child(1):hover, .list_item_btn_cur{border: 2px solid #00afec !important;box-shadow: 0px 0 5px #ccc !important; }
.list_box  .list_title .row{ margin-left: 0px !important;
    margin-right: 0px !important;    padding: 2% 0;}
.list_box  .list_title  [class*='col-xs-4']{padding-left: 0;
    padding-right: 0;}
.list_content_detail{    height: auto;
    border-left: 1px solid #d9d9d9;
    border-right: 1px solid #d9d9d9;}
.detail_row{border-bottom: 1px solid #d9d9d9;}
</style>

<style>
.list_content_title {
    height: 70px;
    font-size: 16px;
    width: 100%;
    color: #333333;
    font-weight: 100;
    padding-left: 1%;
    line-height: 90px;
    border-bottom: 1px solid #d9d9d9;
}
.list_content_detail_left{padding-top:50px;}
.download_content_title{    padding: 50px 0 10px 0;
    font-size: 18px !important;}
.download_content_text{padding: 13px 0;    line-height: 25px;}
.download_content_icons{}
.download_content_icons a, .download_content_instarvision_icons a{    padding: 45px 75px 35px 0;font-size: 14px;}
.download_content_icons a:nth-child(2){text-indent: 8px;}
.download_content_icons a:hover, .download_content_instarvision_icons a:hover, .download_content_tool_icons a:hover{text-decoration: underline;color:#00afec}
.download_content_instarvision_icons a:nth-child(1){width: 180px;}
.download_content_instarvision_icons a:nth-child(2){width: 196px;}
.download_content_tool_icons a{    padding: 45px 55px 35px 0;font-size: 14px;}
.download_content_tool_icons a:nth-child(1){width: 193px;}
.download_content_tool_icons a:nth-child(2){width: 163px;}
.download_content_tool_icons a:nth-child(3){width: 100px;text-indent: 30px;}
.InstarVision_text{line-height: 26px;
    padding: 10px 0 0px;}
.list_content_detail_right{padding-bottom: 4%;}
.list_content_detail_right p{padding-left: 20px;}
</style>
<style>
.accessories_content{border-right: 1px solid #d9d9d9;padding-bottom: 3%;border-bottom: 1px solid #d9d9d9;}
.acc_left{padding: 13% 0 0 5%;}
.acc_left{font-size: 18px;}
.acc_left img{max-width:103px;max-height:100px}
.link_list{padding:10px  0 0 50px;font-size:14px !important;text-align:left;clear:both;}
.link_list a:hover{text-decoration: underline;color:#00afec}
.acc_right{padding: 13% 0% 5%;
    width: 66%;}
.acc_right img{padding: 0 10px 0 0;float:left}
.acc_right_title{padding: 0 0 0 20px;    clear: both;}
</style>
<div class="dl-col-main">

        <div class="page-title">
        <h1>Download Center</h1>
        <p>Select your device model to download the latest firmware, and user manual here.</p>
    </div>


    <div class="list_box ">
        <div class="list_title row">


<div class="row col-xs-12 col-md-6 ">
<div class="list_item col-xs-4">
<p class="list_item_btn_cur" id="list_item_btn_1" onclick="switchTab('list_item', 1)"><img src="/media/wysiwyg/app/sort-outdoor.png" alt="" /></p>
<p>Outdoor cameras</p>
</div>

<div class="list_item col-xs-4">
<p id="list_item_btn_2" onclick="switchTab('list_item', 2)"><img src="/media/wysiwyg/app/sort-Indoor.png" alt="" /></p>
<p>Indoor cameras</p>
</div>

<div class="list_item col-xs-4">
<p id="list_item_btn_3" onclick="switchTab('list_item', 3)"><img src="/media/wysiwyg/app/sort-Lenses.png" alt="" /></p>
<p>Lenses</p>
</div>


</div>

 

 <div class="row col-xs-12 col-md-6 ">
<div class="list_item col-xs-4">
<p id="list_item_btn_4" onclick="switchTab('list_item', 4)"><img src="/media/wysiwyg/app/sort-Heater.png" alt="" /></p>
<p>Heater</p>
</div>


<div class="list_item col-xs-4">
<p id="list_item_btn_5" onclick="switchTab('list_item', 5)"><img src="/media/wysiwyg/app/sort-Accessories.png" alt="" /></p>
<p>Accessories</p>
</div>

<div class="list_item col-xs-4">
<p id="list_item_btn_6" onclick="switchTab('list_item', 6)"><img src="/media/wysiwyg/app/sort-software.png" alt="" /></p>
<p>Software</p>
</div>

</div>
 

</div>


      <div class="list_content">

<div class="list_content_detail" id='list_item_1'>














<style>
.cameras_left{font-size:18px;padding: 6% 0 0 5%;   width: 35%;}
.cameras_left p{padding: 0 0 30px 0; }
.cameras_right{padding: 13% 0 0  0;width: 60%;}
.camera_text{line-height: 25px;font-family: Arial-Normal;}
.cameras_right .link_list{padding: 0px 0 10px 30px !important;}
.pt-10{padding-top: 10px !important;}
.camera_link_list select{width:80%;}
.cameras_left p{padding: 0 0 20% 0;}
.cameras_right .acc_right_title {
    padding: 0 0 35px 0;
}
.tip_icon{padding: 2px 0 0 10px !important;}
.camera_link_list{padding: 10px 0 !important;font-size: 16px !important;
    text-align: left;
    clear: both;}
</style>
<div class="list_content_title">Downloads for your Outdoor VGA Cameras</div>

<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="cameras_left l ">
              <p>Complete Software CD</p>
              <img src="/instar/images/icon-CD-100.png" alt="" />
          </div>
            <div class="cameras_right l">
                   <div class="camera_text">
                         <p>Search tool for all operating systems</p>
                        <p>Link to software updates and help topics</p>
                        <p>New design</span>
                   </div>
                   <p class="camera_link_list"><a href="/instar/downloads/Lense_intructions_2904_5_en.pdf">Run CD</a></p>

            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
           <div class="cameras_left l ">
              <p>INSTAR Camera Tool</p>
              <img src="/instar/images/icon-Camera-tool-100.png" alt="" />
          </div>
            <div class="cameras_right l">
                   <div class="camera_text">
                         <p>This handy tool helps you to find your </p>
                        <p>INSTAR cameras</p>
                        <p>within your home network.</span>
                   </div>
                   <p class="camera_link_list">Please choose your Operating System:</p>
                   <p class="camera_link_list"><select name="tool" id="tool" onchange="window.location.href=this.value">
                          <option value="nothing" selected="selected">Choose OS:</option>
                         <option value="/instar/downloads/INSTAR_Camera_Tool_2.0.9.msi.zip">Microsoft Windows (Alle Versionen)</option>
                         <option value="https://itunes.apple.com/de/app/instar-camera-tool/id584435076?mt=12#">Apple MacOS (Alle Versionen)</option>
                         <option value="/instar/downloads/INSTAR_Camera_Tool_LINUX.zip">Linux (Alle Versionen)</option>
                   </select>
             </p>

            </div>
      </div>
</div>



<style>
#instar_tool { position: relative;cursor: pointer;}
#instar_tool .instar_tool_tooltip{display:none;position: absolute;width: 300px;height: auto;border: 1px solid #d9d9d9;border-radius: 10px;z-index: 100;top: 18px;}
#instar_tool:hover .instar_tool_tooltip, #instar_tool:active .instar_tool_tooltip{display: block;}
.instar_tool_tooltip_title{width: 100%;height: 30px;line-height: 30px;background-color: #f8f8f8; border-top-left-radius: 10px;border-top-right-radius: 10px;    padding: 0 0 0 10px;font-size: 14px;}
.instar_tool_tooltip_content{padding: 10px;background-color: #fff;font-size: 12px;    border-bottom-right-radius: 10px;    border-bottom-left-radius: 10px;}
.instar_tool_tooltip_content p{font-size: 12px;line-height: 20px;}
.instar_tool_tooltip_title img{margin: 9px 0;}
.p-0{padding: 0 !important;}
.cameras_right .pt-15 {padding: 15px 0 10px 30px !important;}
.cameras_right .pb-20{padding-bottom: 20px !important;}
</style>
<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2901</p><img src="/instar/downloads/3001er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>
                  </p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>
<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.01.3.17.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2904</p><img src="/instar/downloads/3003er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 35 please also choose the firmware with 35. Otherwise if it is 25 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>


</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.04.3.17.0</a></p>
            </div>
      </div>
</div>









<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2905</p><img src="/instar/downloads/3005er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.05.3.17.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2905 V2</p><img src="/instar/downloads/3011er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 35 please also choose the firmware with 35. Otherwise if it is 25 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.05.3.27.0</a></p>
            </div>
      </div>
</div>

















<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2905 PoE</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.05.3.97.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2907</p><img src="/instar/downloads/3011er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 35 please also choose the firmware with 35. Otherwise if it is 25 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.07.3.17.0</a></p>
            </div>
      </div>
</div>



 








<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-2908</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.37.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.08.3.17.0</a></p>
            </div>
      </div>

      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-4009</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 35 please also choose the firmware with 35. Otherwise if it is 25 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 40.09.3.17.1</a></p>
            </div>
      </div>
</div>





 








<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-4010</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 40.10.3.17.1</a></p>
            </div>
      </div>

      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-4010 V2</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

</p>
                   <p class="link_list link_list pt-15 pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 40.10.3.27.1</a></p>
            </div>
      </div>
</div>



 


 








<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-4011</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 40.11.3.17.1</a></p>
            </div>
      </div>

      <div class="col-xs-12 col-sm-6  accessories_content camera_content">

      </div>
</div>













</div>

<div class="list_content_detail hide" id='list_item_2'>












<style>
.cameras_left{font-size:18px;padding: 6% 0 0 5%;   width: 35%;}
.cameras_left p{padding: 0 0 30px 0; }
.cameras_right{padding: 13% 0 0  0;width: 60%;}
.camera_text{line-height: 25px;font-family: Arial-Normal;}
.cameras_right .link_list{padding: 0px 0 10px 30px !important;}
.pt-10{padding-top: 10px !important;}
.camera_link_list select{width:80%;}
.cameras_left p{padding: 0 0 20% 0;}
.cameras_right .acc_right_title {
    padding: 0 0 35px 0;
}
.tip_icon{padding: 2px 0 0 10px !important;}
.camera_link_list{padding: 10px 0 !important;font-size: 16px !important;
    text-align: left;
    clear: both;}
</style>
<div class="list_content_title">Downloads for your Outdoor VGA Cameras</div>

<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="cameras_left l ">
              <p>Complete Software CD</p>
              <img src="/instar/images/icon-CD-100.png" alt="" />
          </div>
            <div class="cameras_right l">
                   <div class="camera_text">
                         <p>Search tool for all operating systems</p>
                        <p>Link to software updates and help topics</p>
                        <p>New design</span>
                   </div>
                   <p class="camera_link_list"><a href="/instar/downloads/Lense_intructions_2904_5_en.pdf">Run CD</a></p>

            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
           <div class="cameras_left l ">
              <p>INSTAR Camera Tool</p>
              <img src="/instar/images/icon-Camera-tool-100.png" alt="" />
          </div>
            <div class="cameras_right l">
                   <div class="camera_text">
                         <p>This handy tool helps you to find your </p>
                        <p>INSTAR cameras</p>
                        <p>within your home network.</span>
                   </div>
                   <p class="camera_link_list">Please choose your Operating System:</p>
                   <p class="camera_link_list"><select name="tool" id="tool" onchange="window.location.href=this.value">
                          <option value="nothing" selected="selected">Choose OS:</option>
                         <option value="/instar/downloads/INSTAR_Camera_Tool_2.0.9.msi.zip">Microsoft Windows (Alle Versionen)</option>
                         <option value="https://itunes.apple.com/de/app/instar-camera-tool/id584435076?mt=12#">Apple MacOS (Alle Versionen)</option>
                         <option value="/instar/downloads/INSTAR_Camera_Tool_LINUX.zip">Linux (Alle Versionen)</option>
                   </select>
             </p>

            </div>
      </div>
</div>



<style>
#instar_tool { position: relative;cursor: pointer;}
#instar_tool .instar_tool_tooltip{display:none;position: absolute;width: 300px;height: auto;border: 1px solid #d9d9d9;border-radius: 10px;z-index: 100;top: 18px;}
#instar_tool:hover .instar_tool_tooltip, #instar_tool:active .instar_tool_tooltip{display: block;}
.instar_tool_tooltip_title{width: 100%;height: 30px;line-height: 30px;background-color: #f8f8f8; border-top-left-radius: 10px;border-top-right-radius: 10px;    padding: 0 0 0 10px;font-size: 14px;}
.instar_tool_tooltip_content{padding: 10px;background-color: #fff;font-size: 12px;    border-bottom-right-radius: 10px;    border-bottom-left-radius: 10px;}
.instar_tool_tooltip_content p{font-size: 12px;line-height: 20px;}
.instar_tool_tooltip_title img{margin: 9px 0;}
.p-0{padding: 0 !important;}
.cameras_right .pt-15 {padding: 15px 0 10px 30px !important;}
.cameras_right .pb-20{padding-bottom: 20px !important;}
</style>
<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3001</p><img src="/instar/downloads/3001er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span> 
<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 35 please also choose the firmware with 35. Otherwise if it is 25 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>
                  </p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.25.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>
<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 30.01.3.17.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3003</p><img src="/instar/downloads/3003er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 30.03.3.17.0</a></p>
            </div>
      </div>
</div>









<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3005</p><img src="/instar/downloads/3005er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 37 please also choose the firmware with 37. Otherwise if it is 22 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.37.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.22.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 30.05.3.17.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3010</p><img src="/instar/downloads/3011er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 37 please also choose the firmware with 37. Otherwise if it is 22 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.37.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.22.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 30.10.3.17.0</a></p>
            </div>
      </div>
</div>

















<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3010 POE</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.35.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 29.05.3.97.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3011</p><img src="/instar/downloads/3011er.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>Important notice for choosing the correct firmware!</p>
                 <p>Please pay attention to the second group of digits in the firmware version. If your current firmware has a 37 please also choose the firmware with 37. Otherwise if it is 22 or another number please choose the firmware with 25.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.37.2.59</a></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.22.2.54</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 30.11.3.17.0</a></p>
            </div>
      </div>
</div>



 








<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            <div class="acc_left cameras_left l"><p>IN-3011 POE</p><img src="/instar/downloads/3011poeer.jpg" alt="" /></div>
            <div class="acc_right cameras_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Complete Manual</span></p>
                   <p class="acc_right_title"><img src="/instar/images/icon-firmware-20.png" alt="" /><span class="l">Latest Firmware</span></p>
                   <p class="link_list pb-20"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 57.37.2.59</a></p>
                   <p class="acc_right_title p-0"><img src="/instar/images/icon-WebUI-20.png" alt="" /><span class="l">Latest WebUI</span>

<div id="instar_tool">
      <img class="tip_icon" src="/instar/images/icon-manual-15.png">
      <div class="instar_tool_tooltip">
          <div class="instar_tool_tooltip_title"><img src="/instar/images/icon-lock-11.png"> Important notice</div>
          <div class="instar_tool_tooltip_content">
                 <p>After downloading please unpack the zip file. Also please install the latest firmware "before" installing the new web interface.</p></div>
      </div>
  </div>

</p>
                   <p class="link_list pt-15"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Download Version 30.11.3.97.0</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6  accessories_content camera_content">
            
      </div>
</div>







 











</div>



<div class="list_content_detail hide" id='list_item_3'>









<div class="list_content_title">Lense upgrade guides</div>

<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-2904 & IN-2905 / V2 / POE</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_intructions_2904_5_en.pdf">Installation guide for optional lenses</a></p>
                   <p class="link_list"><a href="/instar/downloads/Wide_angle_guide_2904_5_en.pdf">Installation guide for the 2,2mm wide-angle lense</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-2907</span></p>

                   <p class="link_list"><a href="/instar/downloads/Lense_guide_2907_en.pdf">Installation guide for the 2,2mm wide-angle lense</a></p>
            </div>
      </div>
</div>




<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-3001</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_3001_en.pdf">Installation guide for the 2,2mm wide-angle lense</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-3005</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_3005_en.pdf">Installation guide for the 2,2mm wide-angle lense</a></p>

            </div>
      </div>
</div>




<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-3010 & IN-3011 / POE</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_3010_11_en.pdf">Installation guide for the 2,2mm wide-angle lense</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-4010 & IN-4011</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_4011_en.pdf">Installation guide for the 1,8mm wide-angle lense</a></p>
            </div>
      </div>
</div>












<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-5907 HD / POE</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_5907hd_revised_en.pdf">Old product line</a></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_5907hd_latest_en.pdf">Previous product line</a></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_5907hd_recent_en.pdf">Current product line</a></p>
                   <p class="link_list"><a href="https://youtu.be/e56pETIUOUk">Youtube video tutorial </a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6    accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-6012 HD / POE</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_6012hd_en.pdf">Installation guide for the 4,3mm wide-angle lense</a></p>
            </div>
      </div>
</div>



 



<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-8015 Full HD / POE</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_7011_en.pdf">Installation guide for 8015 lense </a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Lens-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-9008 Full HD / POE</span></p>
                   <p class="link_list"><a href="/instar/downloads/Lense_guide_6012hd_en.pdf">Installation guide the 9008 lense</a></p>
            </div>
      </div>
</div>







 



</div>
<div class="list_content_detail hide" id='list_item_4'>





<div class="list_content_title">Step-by-step guides for installing camera heaters</div>

<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                        <span class="l">heater for IN-2904 / IN-2905 / IN-2907</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_2904_5_7_en.pdf">Downloadable version</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                        <span class="l">heater for IN-2908</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_2908_en.pdf">Downloadable version</a></p>
            </div>
      </div>
</div>




<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                           <span class="l">heater for IN-4009</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_4009_en.pdf">Downloadable version</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                             <span class="l">heater for IN-4010 and IN-4011</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_4010_11_en.pdf">Downloadable version</a></p>

            </div>
      </div>
</div>




<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                         <span class="l">heater for IN-5905 HD</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_5905first_de.pdf">Production before Dec. 2015</a></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_5907new_de.pdf">Production after Dec. 2015</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6    accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                          <span class="l">heater for IN-5907 HD</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_5907_en.pdf">Downloadable version</a></p>
            </div>
      </div>
</div>



 



<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                          <span class="l">heater for IN-7011 HD</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_7011_en.pdf">Downloadable version</a></p>
                   <p class="link_list"><a href="https://youtu.be/E9nLTpDysKQ">Video tutorial </a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
            <div class="acc_left l"><img src="/instar/images/download-Heater-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">Installation manual for</span>
                       <span class="l">heater for IN-9008 Full HD</span></p>
                   <p class="link_list"><a href="/instar/downloads/Heater_9008_en-de.pdf">Downloadable version</a></p>
            </div>
      </div>
</div>








</div>





<div class="list_content_detail hide" id='list_item_5'>


<div class="list_content_title">Accessories</div>

<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/downloads/dl_alarm.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>IN-Alarm 300 - Alarm Sirene</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-Alarm300_web_en.pdf">Quick Installation Guide</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
             <div class="acc_left l"><img src="/instar/downloads/dl_powerline.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>IN-LAN 500 - Powerline Adapter</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-LAN500_web_en.pdf">User Manuals</a></p>
                   <p class="link_list"><a href="/instar/downloads/IN-LAN500p_web_en.pdf">Atheros Tool for Windows</a></p>
            </div>
      </div>
</div>




<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/downloads/dl_mic.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>IN-Mikro 380 - Microphone</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-Mikro380_web_en.pdf">Quick Installation Guide</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
             <div class="acc_left l"><img src="/instar/downloads/dl_motion.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span class="l">IN-Motion Series - </span>
                           <span class="l">External Alarm Sensor</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-Motion300_web_en.pdf">User Manual for IN-Motion 300 PIR Sensor </a></p>
                   <p class="link_list"><a href="/instar/downloads/IN-Motion500_DE_EN_web.pdf">User Manual for IN-Motion 500 Dual Sensor (Micro Wave & PIR)</a></p>
            </div>
      </div>
</div>




<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/downloads/dl_poe.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>IN-PoE 1000 - PoE Injector</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-PoE1000_web_en.pdf">Quick Installation Guide</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6    accessories_content">
             <div class="acc_left l"><img src="/instar/images/download-PoESwich-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>Instruction Manual -</span>
                           <span class="l"> INSTAR PoE Switch</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-PoE4000_DE_EN.pdf">Instruction Manual - IN-PoE4000 4-Port PoE Switch</a></p>
                   <p class="link_list"><a href="/instar/downloads/IN-PoE8000_DE_EN.pdf">Instruction Manual - IN-PoE8000 8-Port Gigabit Switch</a></p>
            </div>
      </div>
</div>



 



<div class="row ">
      <div class="col-xs-12 col-sm-6 accessories_content">
            <div class="acc_left l"><img src="/instar/images/Download940nmInfraredLED-165.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>940nm Infrared LED Boards</span></p>
                   <p class="link_list"><a href="/instar/downloads/IN-2905_940nmLED.pdf">Installation Manual for IN-2905 V2 940nm LED Board</a></p>
                   <p class="link_list"><a href="/instar/downloads/IN-5907_940nmLED.pdf">Installation Manual for IN-5907HD / PoE 940nm LED Board</a></p>
                   <p class="link_list"><a href="/instar/downloads/IN-6012_940nmLED.pdf">Installation Manual for IN-6012HD / PoE 940nm LED Board</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
             <div class="acc_left l"><img src="/instar/downloads/dl_cut.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>IRcut Filter for</span>
                             <span class="l"> IN-3010 / IN-3011 Series</span></p>
                   <p class="link_list"><a href="">Installation manual (downloadable version)</a></p>
            </div>
      </div>
</div>


<div class="row ">
      <div class="col-xs-12 col-sm-6  accessories_content">
            <div class="acc_left l"><img src="/instar/downloads/dl_cable.png" alt="" /></div>
            <div class="acc_right l">
                   <p class="acc_right_title"><img src="/instar/images/icon-manual-20.png" alt="" /><span>CONNECTOR CABLE ( 3M / 5M )</span></p>
                   <p class="link_list"><a href="">Quick Installation Guide for IN-2905 PoE & V1</a></p>
                   <p class="link_list"><a href="">Quick Installation Guide for IN-2905 V2</a></p>
                   <p class="link_list"><a href="">Quick Installation Guide for INSTAR HD Series</a></p>
            </div>
      </div>
      <div class="col-xs-12 col-sm-6   accessories_content">
             
      </div>
</div>
 




</div>





<div class="list_content_detail hide" id='list_item_6'>
<div class="list_content_title">Software</div>

<div class="row detail_row">
      <div class="col-xs-12 col-sm-3 text-center list_content_detail_left">
            <img src="/media/wysiwyg/app/Download-software-200.png" alt="" />
      </div>
      <div class="col-xs-12 col-sm-9 list_content_detail_right">
               <p class="download_content_title">Mobile Smartphone & Tablet APPs</p>
               <p class="download_content_text">We provide you with free Apps to connect to your cameras from everywhere at any time.</p>
               <p class="download_content_text">To the download page:</p>
               <p class="download_content_icons">
                        <a class="ava_iphone l" href="https://itunes.apple.com/de/app/instarvision/id413109553?mt=8">iPhone</a>
                        <a class="ava_iphone l" href="https://itunes.apple.com/de/app/instarvision-for-ipad/id767539403?mt=8">iPad</a>
                        <a class="ava_android l" href="https://play.google.com/store/apps/details?id=de.instar.vision&hl=de">Android</a>
                        <a class="ava_windows l" href="https://www.windowsphone.com/s?appid=b172a082-978b-4574-89e3-bada22f69f49">Windows Phone</a>
                        <a class="instar_blackberry l" href="https://appworld.blackberry.com/webstore/content/59960469">Blackberry</a>
                        <a class="ava_kindle  l" href="https://www.amazon.com/INSTAR-Deutschland-GmbH-InstarVision/dp/B00LW0299C">Kindle</a>
              </p>
      </div>
</div>




<div class="row detail_row">
      <div class="col-xs-12 col-sm-3 text-center list_content_detail_left">
            <img src="/media/wysiwyg/app/Download-instarvision-200.png" alt="" />
      </div>
      <div class="col-xs-12 col-sm-9 list_content_detail_right">
               <p class="download_content_title">InstarVision Security Software (Trial Version)</p>
               <div class="InstarVision_text">
                   <p>Integrate your INSTAR cameras and even cameras from other manufacturers into our mighty software solution which also expands the camera's already built-in features.</p>
<p>Take a look at the countless features during the free 7-day trial period!</p>
             </div>
               <p class="download_content_text">Please choose Software Version:</p>
               <p class="download_content_instarvision_icons">
                        <a class="ava_windows_instarvision l" href="">InstarVision 1.x (for Windows)</a>
                        <a class="ava_macoswin l" href="">InstarVision 2.x (for Windows / MacOS)</a>

              </p>
      </div>
</div>




<div class="row detail_row">
      <div class="col-xs-12 col-sm-3 text-center list_content_detail_left">
            <img src="/media/wysiwyg/app/Download-camera-tool-200.png" alt="" />
      </div>
      <div class="col-xs-12 col-sm-9 list_content_detail_right">
               <p class="download_content_title">INSTAR Camera Tool</p>
               <p class="download_content_text">This handy tool helps you to find your INSTAR cameras within your home network.</p>
               <p class="download_content_text">Please choose your Operating System:</p>
               <p class="download_content_tool_icons">
                        <a class="ava_windows_instarvision l" href="/instar/downloads/INSTAR_Camera_Tool_2.0.9.msi.zip">Microsoft Windows (Alle Versionen)</a>
                        <a class="ava_macos l" href="https://itunes.apple.com/de/app/instar-camera-tool/id584435076?mt=12#">Apple MacOS (Alle Versionen)</a>
                       <a class="ava_linux l" href="/instar/downloads/INSTAR_Camera_Tool_LINUX.zip">Linux (AlleVersionen)</a>
              </p>
      </div>
</div>



</div>
   </div>



 




    </div>
      
 </div>

<script>
    function switchTab(nodeclass, num){
        require(['fullnavi'], function (fullnavi) {
            fullnavi.switchDownloadTabToggle(nodeclass, num);
        });
    }

</script>