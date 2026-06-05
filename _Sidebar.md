Hãy tạo file json từ file jlpt pdf tôi gửi với dữ liệu được tôi quy định như sau
LƯU Ý ĐẦU RA CỦA BẠN LÀ FILE JSON tổng hợp đầy đủ hết tất cả mondai
KHÔNG ĐƯỢC BỎ SÓT DỮ LIỆU
Format 1: Câu hỏi Đơn
Chữ Hán & Từ vựng: Mondai 1, 2, 3, 4, 5
Ngữ pháp: Mondai 1, 2 (Điền sao ★)
{
  "examCode": "N3_07_2018",
  "section": "moji_goi",
  "mondai": 1,
  "type": "single",
  "questions": [
    {
      "questionId": "q1",
      "number": 1,
      "instruction": "ことばの読み方として最もよいものを、1・2・3・4から一つえらびなさい。",
      "content": "塩は台所にありました。",
      "highlight": "塩", 
      "options": [
        {"id": 1, "text": "あぶら"},
        {"id": 2, "text": "まめ"},
        {"id": 3, "text": "しお"},
        {"id": 4, "text": "こめ"}
      ],
      "correctAnswer": 3
    }
  ]
}
Format 2: Câu hỏi Nhóm có Dữ kiện Chung 
Ngữ pháp: Mondai 3 (Điền từ vào đoạn văn)
Đọc hiểu: Mondai 4 (Đoản văn), Mondai 5 (Trung văn), Mondai 6 (Trường văn), Mondai 7 (Tìm kiếm thông tin/Bảng biểu)
{
  "examCode": "N3_07_2018",
  "section": "dokkai",
  "mondai": 5,
  "type": "passage",
  "passageData": {
    "title": "手帳の選び方",
    "text": "秋になり、文房具屋に来年の手帳が並ぶようになった。一般的に... (Toàn bộ nội dung bài đọc)",
    "imageUrl": null 
  },
  "questions": [
    {
      "questionId": "q28",
      "number": 28,
      "content": "「私」が手帳を選ぶときに最も大切だと感じているのは何か。",
      "options": [
        {"id": 1, "text": "書きやすさ、見やすさ"},
        {"id": 2, "text": "大きさ"},
        {"id": 3, "text": "表紙の絵や柄"},
        {"id": 4, "text": "表紙の色"}
      ],
      "correctAnswer": 4
    },
    {
      "questionId": "q29",
      "number": 29,
      "content": "「私」にとって、手帳はどのようなものか。",
      "options": [
        {"id": 1, "text": "いつも身近にあって..."},
        {"id": 2, "text": "いつも身近にあって、自分の気持ちに影響を与えるもの"},
        {"id": 3, "text": "いつも身近にあって..."},
        {"id": 4, "text": "いつも身近にあって..."}
      ],
      "correctAnswer": 2
    }
  ]
}
Format 3: Câu hỏi Nghe Hiểu Đa Phương Tiện (Multimedia / Listening)
Áp dụng cho: Toàn bộ phần Nghe (Choukai)
Mondai 1 & 2: Có đáp án text hoặc hình ảnh in trên giấy.
Mondai 3: Không có gì in trên giấy (chỉ nghe và tự chốt đáp án 1,2,3,4).
Mondai 4: Có hình ảnh mũi tên, 3 đáp án (chỉ nghe).
Mondai 5: Hỏi đáp nhanh, 3 đáp án (chỉ nghe).
{
  "examCode": "N3_07_2018",
  "section": "choukai",
  "mondai": 4,
  "type": "listening",
  "audioUrl": "/assets/audio/N3_07_2018_M4.mp3", 
  "questions": [
    {
      "questionId": "q_choukai_1",
      "number": 1,
      "displayType": "image_only", 
      "questionAudioTiming": {"start": "00:15", "end": "01:20"}, 
      "imageUrl": "/assets/images/N3_07_2018_choukai_m4_1.jpg",
      "options": [
        {"id": 1, "text": ""}, 
        {"id": 2, "text": ""},
        {"id": 3, "text": ""}
      ],
      "correctAnswer": 2
    },
    {
      "questionId": "q_choukai_5",
      "number": 5,
      "displayType": "hidden_options", 
      "questionAudioTiming": {"start": "10:05", "end": "11:10"},
      "imageUrl": null,
      "options": [
        {"id": 1, "text": ""},
        {"id": 2, "text": ""},
        {"id": 3, "text": ""}
      ],
      "correctAnswer": 1
    }
  ]
}
LƯU Ý ĐẦU RA CỦA BẠN LÀ FILE JSON tổng hợp đầy đủ hết tất cả mondai
KHÔNG ĐƯỢC BỎ SÓT DỮ LIỆU 


