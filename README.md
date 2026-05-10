# mawaz-art-unique-calculator-
this calculator is very unique
<!doctype html>
<html lang="en">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Percentage Calculator</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            height: 100%;
            width: 100%;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        .container-wrapper {
            height: 100%;
            width: 100%;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        .card {
            background: white;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
            padding: 40px;
            max-width: 500px;
            width: 100%;
        }

        .title {
            font-size: 32px;
            font-weight: 700;
            color: #333;
            margin-bottom: 10px;
            text-align: center;
        }

        .subtitle {
            text-align: center;
            color: #999;
            margin-bottom: 30px;
            font-size: 14px;
        }

        .tab-buttons {
            display: flex;
            gap: 10px;
            margin-bottom: 30px;
        }

        .tab-btn {
            flex: 1;
            padding: 12px;
            border: none;
            border-radius: 10px;
            font-size: 14px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            background: #f0f0f0;
            color: #666;
        }

        .tab-btn.active {
            background: #667eea;
            color: white;
        }

        .tab-content {
            display: none;
        }

        .tab-content.active {
            display: block;
            animation: fadeIn 0.3s ease;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(10px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .input-group {
            margin-bottom: 20px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
            font-size: 14px;
        }

        input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 8px;
            font-size: 16px;
            transition: border-color 0.3s ease;
        }

        input:focus {
            outline: none;
            border-color: #667eea;
        }

        .calculate-btn {
            width: 100%;
            padding: 14px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s ease, box-shadow 0.2s ease;
            margin-top: 10px;
        }

        .calculate-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 10px 25px rgba(102, 126, 234, 0.4);
        }

        .calculate-btn:active {
            transform: translateY(0);
        }

        .result-box {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 20px;
            border-radius: 12px;
            margin-top: 20px;
            text-align: center;
            display: none;
            animation: slideUp 0.4s ease;
        }

        .result-box.show {
            display: block;
        }

        @keyframes slideUp {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        .result-label {
            font-size: 14px;
            opacity: 0.9;
            margin-bottom: 8px;
        }

        .result-value {
            font-size: 36px;
            font-weight: 700;
        }

        .result-unit {
            font-size: 14px;
            opacity: 0.8;
            margin-top: 5px;
        }
    </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js" type="text/javascript"></script>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
  <script src="/_sdk/element_sdk.js" type="text/javascript"></script>
 </head>
 <body>
  <div class="container-wrapper">
   <div class="card">
    <h1 class="title">Mawaz Mirza Calculator</h1>
    <div class="tab-buttons">
     <button class="tab-btn active" onclick="switchTab('tab1')">% Nikalo</button> <button class="tab-btn" onclick="switchTab('tab2')">Marks %</button>
    </div><!-- Tab 1: Simple Percentage -->
    <div id="tab1" class="tab-content active">
     <div class="input-group">
      <label for="number1">Number</label> <input type="number" id="number1" placeholder="Jaise: 50" step="any">
     </div>
     <div class="input-group">
      <label for="percent1">Percentage (%)</label> <input type="number" id="percent1" placeholder="Jaise: 20" step="any">
     </div><button class="calculate-btn" onclick="calculatePercentage1()">Calculate</button>
     <div class="result-box" id="result1">
      <div class="result-label">
       Answer
      </div>
      <div class="result-value" id="result1-value">
       0
      </div>
      <div class="result-unit">
       is your answer
      </div>
     </div>
    </div><!-- Tab 2: Marks Percentage -->
    <div id="tab2" class="tab-content">
     <div class="input-group">
      <label for="marks">Marks (Jitne Mile)</label> <input type="number" id="marks" placeholder="Jaise: 80" step="any">
     </div>
     <div class="input-group">
      <label for="totalMarks">Total Marks</label> <input type="number" id="totalMarks" placeholder="Jaise: 100" step="any">
     </div><button class="calculate-btn" onclick="calculatePercentage2()">Calculate</button>
     <div class="result-box" id="result2">
      <div class="result-label">
       Aapka Percentage
      </div>
      <div class="result-value" id="result2-value">
       0
      </div>
      <div class="result-unit">
       %
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
        function switchTab(tabName) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.remove('active');
            });
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('active');
            });

            // Show selected tab
            document.getElementById(tabName).classList.add('active');
            event.target.classList.add('active');

            // Hide results
            document.getElementById('result1').classList.remove('show');
            document.getElementById('result2').classList.remove('show');
        }

        function calculatePercentage1() {
            const number = parseFloat(document.getElementById('number1').value);
            const percent = parseFloat(document.getElementById('percent1').value);

            if (isNaN(number) || isNaN(percent)) {
                alert('Dono numbers sahi se enter karein!');
                return;
            }

            const result = (number * percent) / 100;
            document.getElementById('result1-value').textContent = result.toFixed(2);
            document.getElementById('result1').classList.add('show');
        }

        function calculatePercentage2() {
            const marks = parseFloat(document.getElementById('marks').value);
            const totalMarks = parseFloat(document.getElementById('totalMarks').value);

            if (isNaN(marks) || isNaN(totalMarks) || totalMarks === 0) {
                alert('Sahi numbers enter karein!');
                return;
            }

            const percentage = (marks / totalMarks) * 100;
            document.getElementById('result2-value').textContent = percentage.toFixed(2);
            document.getElementById('result2').classList.add('show');
        }

        // Allow Enter key to calculate
        document.addEventListener('keypress', function(event) {
            if (event.key === 'Enter') {
                const activeTab = document.querySelector('.tab-content.active').id;
                if (activeTab === 'tab1') {
                    calculatePercentage1();
                } else if (activeTab === 'tab2') {
                    calculatePercentage2();
                }
            }
        });
    </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9d9d3faae53497dc',t:'MTc3MzA5MjUzOC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
