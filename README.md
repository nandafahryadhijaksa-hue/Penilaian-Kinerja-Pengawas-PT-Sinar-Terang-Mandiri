<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tabel Penilaian Pengawas</title>
    <style>
        * {
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            margin: 0;
            padding: 20px;
            background-color: #f5f7fa;
            color: #333;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background-color: white;
            border-radius: 8px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            overflow: hidden;
        }
        
        .header {
            background-color: #2c3e50;
            color: white;
            padding: 20px;
            text-align: center;
        }
        
        .header h1 {
            margin: 0;
            font-size: 24px;
        }
        
        .table-container {
            overflow-x: auto;
            padding: 20px;
        }
        
        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 1000px;
        }
        
        th, td {
            border: 1px solid #ddd;
            padding: 12px 15px;
            text-align: left;
            vertical-align: top;
        }
        
        thead th {
            background-color: #3498db;
            color: white;
            font-weight: 600;
            position: sticky;
            top: 0;
            text-align: center;
        }
        
        tbody tr:nth-child(even) {
            background-color: #f8f9fa;
        }
        
        tbody tr:hover {
            background-color: #e8f4fc;
        }
        
        .no-column {
            width: 40px;
            text-align: center;
        }
        
        .aktifitas-column {
            width: 200px;
            font-weight: 600;
        }
        
        .nilai-column {
            width: 220px;
        }
        
        .parameter-list {
            margin: 0;
            padding-left: 20px;
        }
        
        .parameter-list li {
            margin-bottom: 8px;
        }
        
        .footer {
            padding: 15px 20px;
            background-color: #ecf0f1;
            text-align: center;
            font-size: 14px;
            color: #7f8c8d;
        }
        
        @media (max-width: 768px) {
            body {
                padding: 10px;
            }
            
            .header h1 {
                font-size: 20px;
            }
            
            .table-container {
                padding: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1>Tabel Penilaian Kinerja Pengawas PT Sinar Terang Mandiri Site Weda Bay Nickel</h1>
        </div>
        
        <div class="table-container">
            <table>
                <thead>
                    <tr>
                        <th class="no-column">No</th>
                        <th class="aktifitas-column">Aktifitas</th>
                        <th class="nilai-column">1</th>
                        <th class="nilai-column">2</th>
                        <th class="nilai-column">3</th>
                        <th class="nilai-column">4</th>
                        <th class="nilai-column">5</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td class="no-column">1</td>
                        <td class="aktifitas-column">Pemahaman Inspeksi</td>
                        <td>Pengawas tidak Memahami tujuan dan prosedur pelaksanaan inspeksi</td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan inspeksi.</li>
                                <li>Pengawas belum melaksanakan inspeksi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas belum konsisten dalam mengidentifikasi semua temuan di area kerjanya (tedapat temuan hasil pendampingan, namun belum diidentifikasi oleh pengawas).</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan inspeksi.</li>
                                <li>Pengawas telah melaksanakan inspeksi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas belum konsisten dalam menindak lanjuti setiap temuan.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan inspeksi.</li>
                                <li>Pengawas telah melaksanakan inspeksi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas lah mengidentifikasi semua temuan di area kerjanya.</li>
                                <li>Pengawas telah konsisten dalam menindak lanjuti setiap temuan.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan inspeksi.</li>
                                <li>Pengawas telah melaksanakan inspeksi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas telah mengidentifikasi semua temuan di area kerjanya.</li>
                                <li>Pengawas telah konsisten dalam menindak lanjuti setiap temuan.</li>
                                <li>Tidak ada temuan saat pelaksanaan pendampingan inspeksi kepada pengawas.</li>
                            </ol>
                        </td>
                    </tr>
                    <tr>
                        <td class="no-column">2</td>
                        <td class="aktifitas-column">Pemahaman Observasi</td>
                        <td>Pengawas tidak Memahami tujuan dan prosedur pelaksanaan observasi</td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan observasi.</li>
                                <li>Pengawas belum melaksanakan observasi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas belum konsisten dalam mengidentifikasi semua temuan di area kerjanya (masih ada temuan dari hasil pendampingan, namun belum diidentifikasi oleh pengawas).</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan observasi.</li>
                                <li>Pengawas telah melaksanakan observasi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas belum konsisten dalam menindak lanjuti setiap temuan.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan observasi.</li>
                                <li>Pengawas telah melaksanakan observasi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas telah mengidentifikasi semua temuan di area kerjanya dengan konsisten.</li>
                                <li>Pengawas telah konsisten dalam menindak lanjuti setiap temuan.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami mekanisme dan tujuan pelaksanan observasi.</li>
                                <li>Pengawas telah melaksanakan observasi sesuai prosedur yang telah ditetapkan.</li>
                                <li>Pengawas telah mengidentifikasi semua temuan di area kerjanya dengan konsisten.</li>
                                <li>Pengawas telah konsisten dalam menindak lanjuti setiap temuan.</li>
                                <li>Tidak ada temuan pelanggaran saat pelaksanaan penampingan observasi kepada pengawas.</li>
                            </ol>
                        </td>
                    </tr>
                    <tr>
                        <td class="no-column">3</td>
                        <td class="aktifitas-column">Pemahaman Impelementasi Risk Assessment</td>
                        <td>Pengawas tidak Memahami tujuan dan prosedur pelaksanaan risk assessment</td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami tujuan dan prosedur risk assessment.</li>
                                <li>Pengawas belum mampu mengidentifikasi bahaya pada pekerjaan yang sedang diawasi.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami tujuan dan prosedur risk assessment.</li>
                                <li>Pengawas mampu mengidentifikasi bahaya pada pekerjaan yang sedang diawasi.</li>
                                <li>Pengawas belum mampu menilai resiko.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami tujuan dan prosedur risk assessment.</li>
                                <li>Pengawas mampu mengidentifikasi bahaya pada pekerjaan yang sedang diawasi</li>
                                <li>Pengawas mampu menilai resiko</li>
                                <li>Pengawas belum mampu mengidentifikasi kontrol yang diperlukan</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami tujuan dan prosedur risk assessment.</li>
                                <li>Pengawas mampu mengidentifikasi bahaya pada pekerjaan yang sedang diawasi</li>
                                <li>Pengawas mampu menilai resiko</li>
                                <li>Pengawas mampu mengidentifikasi kontrol yang diperlukan</li>
                                <li>Pengawas dapat memastikan control yang diperlukan dipekerjaannnya dipenuhi</li>
                            </ol>
                        </td>
                    </tr>
                    <tr>
                        <td class="no-column">4</td>
                        <td class="aktifitas-column">Pemahaman Dan Impelementasi Prosedur Kerja</td>
                        <td>Pengawas belum Memahami prosedur pekerjaannya dan pekerjaan yang diawasinya</td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami prosedur kerja terkait dengan pekerjaannya dan pekerjaan yang diawasinya</li>
                                <li>Pengawas belum konsistem dalam Mengimplementasikan di area kerjanya</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah memahami prosedur kerja terkait dengan pekerjaannya dan pekerjaan yang diawasinya</li>
                                <li>Pengawas telah Mengimplementasikan Prosedur pekerjaannya</li>
                                <li>Belum konsisten dalam menindak pelanggaran yang dilakukan subordinat sesuai peraturan berlaku.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas Memahami prosedur kerja terkait dengan pekerjaannya dan pekerjaan yang diawasinya.</li>
                                <li>Pengawas telah Menjalankan Prosedur kerja dengan konsisten.</li>
                                <li>Saat Pendampingan masih ditemukan pelanggaran oleh subordinat, namun pengawas telah menindak lanjuti sesuai peraturan yang berlaku.</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas memahami prosedur kerja terkait dengan pekerjaannya dan pekerjaan yang diawasinya.</li>
                                <li>Pengawas telah Menjalankan Prosedur kerja dengan konsisten.</li>
                                <li>Pada saat pendampingan tidak ditemukan Pelanggaran oleh subordinat.</li>
                            </ol>
                        </td>
                    </tr>
                    <tr>
                        <td class="no-column">5</td>
                        <td class="aktifitas-column">Kualitas Pelaksanaan SAP</td>
                        <td>Pengawas sama sekali belum mengetauhi tujuan dan prosedur pembuatan SAP.</td>
                        <td>Pengawas telah mengetahui prosedur SAP namun hanya melaksanakan sebagian kewajiban dalam prosedur SAP.</td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah mengetauhi tujuan dan semua prosedur SAP</li>
                                <li>Dalam pambuatan SAP masih telah sesuai dengan prosedur</li>
                                <li>Pencapaian SAP masih belum 100%</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah mengetauhui tujuan dan semua prosedur SAP</li>
                                <li>Pembuatan SAP telah sesuai dengan prosedur.</li>
                                <li>Pencapaian SAP telah konsisten 100%</li>
                                <li>Follow up SAP masih belum konsisten ditindak lanjuti</li>
                            </ol>
                        </td>
                        <td>
                            <ol class="parameter-list">
                                <li>Pengawas telah mengetauhi tujuan dan semua prosedur SAP.</li>
                                <li>Pencapaian SAP telah konsisten 100%</li>
                                <li>Pembuatan SAP telah sesuai dengan prosedur.</li>
                                <li>Follow up SAP telah konsisten ditindak lanjuti</li>
                            </ol>
                        </td>
                    </tr>
                </tbody>
            </table>
        </div>
        
        <div class="footer">
            <p>Tabel Penilaian Kinerja Pengawas - Disusun berdasarkan parameter penilaian yang telah ditetapkan Oleh Dept. HSET PT. Sinar Terang Mandiri Site Weda Bay Nickel</p>
        </div>
    </div>
</body>
</html>
