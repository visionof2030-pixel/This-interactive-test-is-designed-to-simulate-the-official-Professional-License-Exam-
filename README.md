<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>تصدير PDF متعدد الصفحات</title>
<style>
    body {
        font-family: 'Tajawal', sans-serif;
        padding: 20px;
    }
    .content {
        width: 800px;
        margin: auto;
    }
    h1, p {
        margin: 20px 0;
    }
    button {
        padding: 10px 20px;
        font-size: 16px;
        cursor: pointer;
    }
</style>
</head>
<body>

<div class="content" id="content">
    <h1>عنوان التقرير</h1>
    <p>هذا نص تجريبي لتوليد PDF بعدة صفحات. كرر المحتوى لتجربة الصفحات المتعددة.</p>
    <p>يمكنك إضافة أي محتوى HTML هنا، مثل الجداول، الصور، النصوص الطويلة، إلخ.</p>
    <p>كرر هذا النص عدة مرات لتوليد أكثر من صفحة.</p>
    <p>صفحة 2...</p>
    <p>صفحة 3...</p>
    <p>صفحة 4...</p>
    <p>صفحة 5...</p>
</div>

<button onclick="generatePDF()">تصدير PDF</button>

<!-- مكتبات jsPDF و html2canvas -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script>
    async function generatePDF() {
        const { jsPDF } = window.jspdf;
        const doc = new jsPDF('p', 'pt', 'a4'); // 'p' للعمودي، 'pt' للوحدات بنقاط، 'a4' لحجم الورقة
        
        const content = document.getElementById('content');

        // استخدم html2canvas لتحويل HTML إلى صورة
        const canvas = await html2canvas(content, { scale: 2 });
        const imgData = canvas.toDataURL('image/png');

        const imgWidth = 595.28; // عرض صفحة A4 بوحدة pt
        const pageHeight = 841.89; // ارتفاع صفحة A4
        const imgHeight = canvas.height * imgWidth / canvas.width;
        let heightLeft = imgHeight;
        let position = 0;

        doc.addImage(imgData, 'PNG', 0, position, imgWidth, imgHeight);
        heightLeft -= pageHeight;

        while (heightLeft > 0) {
            position = heightLeft - imgHeight;
            doc.addPage();
            doc.addImage(imgData, 'PNG', 0, position, imgWidth, imgHeight);
            heightLeft -= pageHeight;
        }

        doc.save('تقرير.pdf');
    }
</script>
</body>
</html>
