
// function doPost(e) {
//     var search = e.parameter.search;
//     var htmlOutput = HtmlService.createTemplateFromFile('index');
//     htmlOutput.search = search;
//     return htmlOutput.evaluate();
// }
function doGet() {
  return HtmlService.createTemplateFromFile('index').evaluate();
}

function doPost(e) {
  var search = e.parameter.search;
  return ContentService.createTextOutput("คุณค้นหา: " + search);
}

function include(filename) {
  return HtmlService.createTemplateFromFile(filename).getContent();
}

// ====== เพิ่มฟังก์ชัน doGet() ใหม่ 43-64
// function doGet(e) {
//   // สำหรับเช็คเลขบัตรประชาชน
//   if (e.parameter.action === 'checkId') {
//     const citizenId = e.parameter.id;
    
//     if (!citizenId) {
//       return ContentService
//         .createTextOutput(JSON.stringify({exists: false, error: 'No ID provided'}))
//         .setMimeType(ContentService.MimeType.JSON);
//     }
    
//     const result = checkCitizenId(citizenId);
    
//     return ContentService
//       .createTextOutput(JSON.stringify(result))
//       .setMimeType(ContentService.MimeType.JSON);
//   }
  
//   // ถ้าไม่ใช่การเช็ค ID ให้ render หน้าเว็บปกติ
//   return HtmlService.createHtmlOutputFromFile('index');
// }


///---- ดึงทุกวิชา
function getAllSheetsData() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheets = ss.getSheets();
  var allData = {};

  sheets.forEach(sheet => {
    var sheetName = sheet.getName(); // ชื่อชีต
    var dataRange = sheet.getDataRange();
    var dataValues = dataRange.getDisplayValues();
    allData[sheetName] = dataValues; // เก็บเป็น object: ชื่อชีต => ข้อมูล
  });
  Logger.log(allData); //--- check data
  return allData;
}


function getUrl(){
    var url =ScriptApp.getService().getUrl();
    return url;
    Logger.log(url)
}


function getStudentList() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();

  var sheets = ss.getSheets();
  var allStudents = [];

  sheets.forEach(function(sheet){
    var data = sheet.getRange('A2:C' + sheet.getLastRow()).getValues(); // ปรับให้ dynamic ตามจำนวน row
    data.forEach(function(row){
      var id = row[0].toString().trim();
      var name = row[1].toString().trim();
      var year = row[2].toString().trim();
      if(id && name && year){
        allStudents.push({id: id, name: name, year: year});
      }
    });
  });

  // กรองเฉพาะ unique id
  var uniqueMap = {};
  var uniqueStudents = [];
  allStudents.forEach(function(s){
    if(!uniqueMap[s.id]){
      uniqueMap[s.id] = true;
      uniqueStudents.push(s);
    }
  });

  return uniqueStudents;
}

