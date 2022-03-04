Welcome to the image_in_javascript wiki!
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap Example</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/css/bootstrap.min.css">
  <script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/popper.js@1.16.1/dist/umd/popper.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.1/dist/js/bootstrap.bundle.min.js"></script>

  <style type="text/css">
.box-inner {
    background: #fff;
    background-repeat: no-repeat;
    background-position: top center;
    border: 1px dashed #dddddd;
    padding: 0px;
    -webkit-transition: all ease .4s;
    transition: all ease .4s;
    cursor: pointer;
    border-radius: 5px;
    margin-bottom: 10px;
    overflow: hidden;
}

.box-inner input[type="file"] {
    position: absolute;
    height: 70%;
    left: 15px;
    top: 0px;
    width: 100%;
}

.box-inner span {
    margin: 0;
    font-size: 14px;
    font-weight: 500;
    color: #999;
    display: inline-block;
    padding: 5px 0px;
}
</style>

</head>
<body>

<div class="container">
 



<div class="row">
  <div class="col-4">
    <div class="box-inner">
      <input type="file" id="img1" name="portfolio[]" accept="image/png,image/jpg,image/jpeg" style="opacity: 0" onchange="loadFile1i(event)">
      <center><img id="output1i" style="width: 100px; height: 100px; display: none;"></center>
      <center><span id="att11i" style="color: #626262;">
      <img class="img-fluid" src="https://sharukh.dbtechserver.online/betasker/img/browse.png">
      </span></center>
      <center><span id="att1s1i" onclick="hideatt1i()" style="color: red; display: none;">Remove File</span></center>
      </div>
      </div>
  </div>
</div>  



<script type="text/javascript">

document.getElementById("output1i").style.display = "none";
document.getElementById("att1s1i").style.display = "none";

var loadFile1i = function(event) {
document.getElementById("att11i").style.display = "none";
document.getElementById("att1s1i").style.display = "block";
document.getElementById("output1i").style.display = "block";
var output1i = document.getElementById('output1i');
output1i.src = URL.createObjectURL(event.target.files[0]);
document.getElementById("hideset1i").style.display = "none";
};
function hideatt1i() {
document.getElementById("output1i").style.display = "none";
document.getElementById("att11i").style.display = "block";
document.getElementById("att1s1i").style.display = "none";
document.getElementById("img1").value = null;


}
</script>



</body>
</html>
