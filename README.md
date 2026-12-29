# Đồ án Xử lý ảnh: Ghép ảnh Trực giao (Orthomosaic Photogrammetry Pipeline)

Dự án xây dựng quy trình xử lý ảnh bay chụp UAV để tạo **ảnh trực giao chuẩn hệ tọa độ GIS (GeoTIFF — UTM Zone 17N, `EPSG:32617`)** theo kiến trúc tương tự WebODM/OpenSfM, bao gồm 4 giai đoạn chính từ Tiền xử lý ảnh, Trích xuất & So khớp đặc trưng, Tái tạo 3D (Incremental SfM + Bundle Adjustment + Semi-Dense Stereo MVS) đến Dựng DSM 2.5D, Trực giao hóa và Hòa trộn ảnh.

---

## 1. Cấu trúc thư mục dự án

```text
Do_an_Xu_ly_anh - Ghep_anh_truc_giao/
├── README.md
├── .gitignore
├── Source_Code/
│   ├── requirements.txt
│   ├── Buoc2_TienXuLy_DataPreprocessing.ipynb
│   ├── Buoc3_TrichXuat_SIFT_Tracks.ipynb
│   ├── Buoc4_SfM_3D_Bundle_Adjustment.ipynb
│   └── Buoc5_DSM_Ortho_Seamline_GeoTIFF.ipynb
└── dataset/
    └── odm-sheffield-cross-<mã_ngẫu_nhiên>/    # Giải nén trực tiếp vào dataset/ (không cần đổi tên)
        ├── images/                             # 172 ảnh gốc UAV (*.JPG, 4000x3000 px)
        ├── cameras.json                        # Ma trận nội tại K và hệ số méo thấu kính D
        ├── images.json                         # Tọa độ GPS EXIF của từng ảnh
        ├── gcp_file.txt                        # Tọa độ điểm khống chế mặt đất (GCP, tùy chọn)
        └── odm_orthophoto/
            └── odm_orthophoto.tif              # Ảnh trực giao WebODM để đối chiếu (tùy chọn)
```

> **Lưu ý:** Cả 4 notebook đều tự động quét và nhận diện thư mục dataset bên trong `dataset/` (hoặc `MyDrive/` trên Google Colab) dựa trên các tệp cấu trúc (`images/`, `cameras.json`, `images.json`), **không phụ thuộc vào mã hậu tố ngẫu nhiên** do DroneDB sinh ra khi tải về. Bạn cũng có thể giải nén trực tiếp các tệp vào trong `dataset/` mà không cần tạo thư mục con.

---

## 2. Tải và chuẩn bị Dataset

Bộ dữ liệu mẫu sử dụng trong đồ án là **Sheffield Cross** (172 ảnh UAV chụp bởi camera DJI FC300S độ phân giải `4000×3000 px`, hệ tọa độ UTM Zone 17N):

1. Truy cập trang dữ liệu trên DroneDB:
   - **Link tải:** https://hub.dronedb.app/r/odm/sheffield-cross
2. Tải toàn bộ bộ dữ liệu về máy và giải nén vào thư mục `dataset/` (giữ nguyên tên thư mục tải về, ví dụ `dataset/odm-sheffield-cross-XXXXXXXX/`, hoặc giải nén trực tiếp vào `dataset/`).
3. Kiểm tra bên trong thư mục dataset vừa giải nén phải có tối thiểu:
   - `images/` chứa các ảnh `.JPG`
   - `cameras.json`
   - `images.json`
   - `gcp_file.txt` *(nếu muốn chạy Georeferenced Bundle Adjustment với điểm khống chế GCP)*
   - `odm_orthophoto/odm_orthophoto.tif` *(tùy chọn — chỉ dùng ở cell cuối của Bước 5 để đối chiếu định lượng với WebODM)*

---

## 3. Cài đặt môi trường

### Cách 1: Chạy trên máy cá nhân (Local PC — Khuyến nghị Python 3.9–3.11)

1. Tạo và kích hoạt môi trường ảo (khuyến nghị):

   **Windows (PowerShell):**
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

   **Linux / macOS:**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Cài đặt các thư viện cần thiết:
   ```bash
   pip install -r Source_Code/requirements.txt
   ```

3. *(Tùy chọn — Khuyến nghị nếu có GPU NVIDIA)* Cài đặt **PyTorch hỗ trợ CUDA** để tăng tốc bước so khớp đặc trưng RootSIFT ở Bước 3 (xem lệnh phù hợp với phiên bản CUDA tại https://pytorch.org/get-started/locally/):
   ```bash
   pip install torch --index-url https://download.pytorch.org/whl/cu121
   ```
   *(Nếu không cài PyTorch hoặc máy không có GPU, Bước 3 sẽ tự động chuyển sang chạy CPU FLANN đa luồng mà không gây lỗi.)*

4. Mở Jupyter Notebook từ trong thư mục `Source_Code`:
   ```bash
   cd Source_Code
   jupyter notebook
   ```

### Cách 2: Chạy trên Google Colab

1. Tải thư mục dataset vừa giải nén lên Google Drive vào `MyDrive/` (hoặc `MyDrive/dataset/`), giữ nguyên tên thư mục không cần đổi.
2. Mở lần lượt từng file `.ipynb` trong `Source_Code/` bằng Google Colab (nên chọn Runtime **GPU T4** cho Bước 3 để chạy nhanh hơn).
3. Cho phép quyền Mount Google Drive khi chạy cell đầu tiên. Thư viện `rasterio` ở Bước 5 sẽ tự động được cài đặt nếu Colab chưa có sẵn.

---

## 4. Hướng dẫn chạy chương trình (Tuần tự từ Bước 2 đến Bước 5)

Chạy lần lượt 4 notebook theo đúng thứ tự sau (mỗi bước đọc đầu ra của bước liền trước):

| Thứ tự | Notebook | Chức năng chính | Đầu ra tạo mới trong thư mục dataset |
| :---: | :--- | :--- | :--- |
| **1** | `Buoc2_TienXuLy_DataPreprocessing.ipynb` | Đọc `cameras.json`, lọc ảnh mờ (Laplacian), khử méo thấu kính Brown-Conrady, xuất song song 2 nhánh độ phân giải. | `undistorted_rgb/` (`4000×3000 px`), `preprocessed/` (`2400×1800 px`, CLAHE LAB + Bilateral) |
| **2** | `Buoc3_TrichXuat_SIFT_Tracks.ipynb` | Lập đồ thị lân cận GPS ($\le 45\text{ m}$), trích xuất `15,000` SIFT + RootSIFT/ảnh, so khớp đối xứng (GPU PyTorch hoặc CPU FLANN) + Essential Matrix RANSAC, gom tracks (DSU). | `features/clean_tracks.json`, `features/two_view_tracks.json`, `features/step3_summary.json` |
| **3** | `Buoc4_SfM_3D_Bundle_Adjustment.ipynb` | Incremental SfM + Local/Global Sparse Bundle Adjustment, căn chỉnh hệ UTM 17N (Umeyama SVD + Vertical Datum Offset + Georeferenced BA với GPS/GCP), giao hội 2-view và tái tạo đám mây điểm bán dày Semi-Dense Stereo MVS (`StereoSGBM` + LRC + Voxel 2.5D Median). | `sfm_output/sfm_bundle_output.npz`, `sfm_output/sparse_cloud_utm.ply` |
| **4** | `Buoc5_DSM_Ortho_Seamline_GeoTIFF.ipynb` | Dựng DSM 2.5D lai lõi–viền (GSD `4.0 cm/px`), trực giao hóa vi sai Full-Res `4000×3000 px`, chọn Nadir Seamline, cân màu toàn cục (Global Gain), hòa trộn 4 tầng Laplacian Blending, xuất GeoTIFF và kiểm định với WebODM. | `orthomosaic_output/orthophoto_pipeline_result.tif`, ảnh xem trước và báo cáo đối chiếu |

---

## 5. Kết quả đầu ra chính

Sau khi chạy xong Bước 5, các sản phẩm chính nằm trong thư mục dataset:

- **Ảnh trực giao chuẩn GIS:** `orthomosaic_output/orthophoto_pipeline_result.tif` (hệ tọa độ `EPSG:32617`, có thể mở trực tiếp bằng **QGIS** hoặc phần mềm GIS bất kỳ).
- **Đám mây điểm 3D:** `sfm_output/sparse_cloud_utm.ply` (có thể xem bằng **CloudCompare** hoặc **MeshLab**).
- **Yêu cầu phần cứng khuyến nghị:** RAM từ 8–16 GB, ổ cứng trống khoảng 3–5 GB cho ảnh trung gian và kết quả xuất.
