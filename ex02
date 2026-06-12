'''
Phân tích lỗi:
    - IndexError xảy ra khi chương trình cố gắng truy cập vào 
    một chỉ số (index) không tồn tại trong bộ dữ liệu Tuple.
        - Với tuyển thủ SofM, API bị lỗi nên tuple chỉ trả về 2 phần tử: ("SofM", 150). 
        Trong Python, chỉ số của tuple này chỉ chạy từ 0 đến 1. Khi dòng lệnh r = p[2] 
        cố gắng truy xuất phần tử ở vị trí thứ 3 (index 2), Python không tìm thấy và 
        ngay lập tức ném ra lỗi IndexError làm dừng chương trình.
    - Chương trình sẽ sập ở dòng tính toán tiền thưởng: b = (m * 10) + (int(r) * 0.5).
    Tên của lỗi: ValueError
    - Khi chương trình bị sập, dòng chữ cuối cùng được in ra console trước đoạn mã lỗi 
    (Traceback) sẽ cho ta biết chính xác bản ghi nào đang được xử lý. Nhờ vậy, lập trình 
    viên định vị được ngay lập tức dữ liệu của tuyển thủ nào đang bị lỗi (SofM) để khoanh vùng và sửa chữa
    - Các biến ds, p, t, m, r, b là những biến viết tắt, hoàn toàn không có nghĩa trong bối cảnh nghiệp vụ 
    Esports, khiến mã nguồn trở nên tối nghĩa và khó bảo trì.
    Đổi tên thành:
        ds -> player_records
        p -> record
        t -> player_name
        m -> matches_played
        r -> mmr_score
        b -> bonus_rp
'''

# Sửa code
# Dữ liệu từ API: (Tên, Số trận, MMR)
player_records = [
    ("Levi", 120, 2500),      # Dữ liệu chuẩn
    ("SofM", 150),            # Lỗi API: Bị thiếu mất trường MMR (Tuple chỉ có 2 phần tử)
    ("Optimus", 100, "N/A")   # Lỗi dữ liệu: Điểm MMR bị ghi chữ "N/A"
]

def calculate_bonus(matches, mmr):
    """
    Hàm chuyên biệt để ép kiểu dữ liệu và tính toán tiền thưởng RP.
    Có thể ném ra ValueError nếu tham số mmr không thể ép kiểu sang int.
    """
    # Công thức tính thưởng: Bonus RP = (Số trận * 10) + (Điểm MMR * 0.5)
    bonus_rp = (matches * 10) + (int(mmr) * 0.5)
    return bonus_rp


def process_bonus_payout(player_records):
    """
    Hàm duyệt danh sách hồ sơ tuyển thủ, điều phối tính toán và bẫy lỗi hệ thống.
    """
    print("--- BẢNG TÍNH THƯỞNG RP ---")
    
    for record in player_records:
        # Bước debug chủ động: Theo dõi bản ghi đang xử lý
        # print(f"[Debug] Đang xử lý bản ghi: {record}") 
        
        try:
            # 1. Kiểm tra và trích xuất dữ liệu từ tuple (Bẫy IndexError nếu thiếu phần tử)
            player_name = record[0]
            matches = record[1]
            mmr = record[2]  
            
            # 2. Tính toán tiền thưởng (Bẫy ValueError nếu dữ liệu MMR lỗi)
            bonus = calculate_bonus(matches, mmr)
            print(f"Tuyển thủ {player_name} nhận được {bonus} RP")
            
        except IndexError:
            # Xử lý trường hợp Tuple bị thiếu thông tin (như trường hợp của SofM)
            # Vì lúc này không lấy được record[0], ta tạm lấy phần tử đầu tiên nếu có
            current_name = record[0] if len(record) > 0 else "Ẩn danh"
            print(f"Tuyển thủ {current_name}: Lỗi - Hồ sơ bị thiếu thông tin!")
            continue  # Bỏ qua và tiếp tục xử lý tuyển thủ tiếp theo
            
        except ValueError:
            # Xử lý trường hợp dữ liệu không hợp lệ (như trường hợp của Optimus)
            print(f"Tuyển thủ {player_name}: Lỗi - Dữ liệu MMR không hợp lệ!")
            continue  # Bỏ qua và tiếp tục xử lý tuyển thủ tiếp theo

    print("--- HOÀN TẤT ---")

# Chạy hệ thống
process_bonus_payout(player_records)