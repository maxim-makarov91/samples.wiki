`
var removeADVDiv = function(){
    var element = document.getElementById("advdiv");
    element.parentNode.removeChild(element);
};


var advGetter = function() {
    var xhr = new XMLHttpRequest();
    xhr.open('GET', '/api/v1/ad', true);
    xhr.send();

    xhr.onreadystatechange = function () { // (3)
        if (xhr.readyState != 4) return;

        if (xhr.status != 200) {
            // alert(xhr.status + ': ' + xhr.statusText);
        } else {
            var response = JSON.parse(xhr.responseText);
            var styleRaw = ".adv-center{position:fixed;background:url(" + response.imgURL + ");size: 480px 480px;border:none;top:50%;left:50%;transform: translate(-50%, -50%);z-index:1;}";
            var div = document.createElement('div');
            var style = document.createElement('style');
            div.id = 'advdiv';
            var html = '<link href="' + response.ref + '"><div class="adv-center"><img src="/img"/></div></link>';
            style.innerHTML = styleRaw;
            document.head.appendChild(style);

            div.innerHTML = html;
            document.body.appendChild(div);
            setTimeout(removeADVDiv, 10500);
        }

    };
};

setInterval(advGetter, 30000);`