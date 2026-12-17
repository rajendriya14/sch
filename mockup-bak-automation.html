<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>transFORCE — Automation BAK</title>
    <!-- Google Font: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.11.0/font/bootstrap-icons.css">
    <script src="https://cdn.jsdelivr.net/npm/xlsx@0.18.5/dist/xlsx.full.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/jszip@3.10.1/dist/jszip.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/pdfjs-dist@3.11.174/build/pdf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
    <style>
        :root {
            --brand-wine: #8B1528;
            --brand-wine-hover: #721020;
            --dark-navy: #0F172A;
            --text-dark: #1E293B;
            --text-muted: #64748B;
            --text-subtle: #94A3B8;
            --border-light: #E2E8F0;
            --bg-canvas: #F8FAFC;
            --teal-accent: #0D9488;
            --teal-btn: #6AA8A1;
            --teal-btn-hover: #57938C;
            --teal-border: #14B8A6;
            --indigo-soft: #EEF2FF;
            --indigo-text: #4F46E5;
        }

        * { box-sizing: border-box; }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
            background-color: var(--bg-canvas);
            color: var(--text-dark);
            font-size: 13.5px;
            margin: 0;
            padding: 0 0 64px 0;
            -webkit-font-smoothing: antialiased;
        }

        /* =========================================================
           1. TOP HEADER BAR (DECORATIVE / NON-FUNCTIONAL)
        ========================================================= */
        .tf-topbar {
            background: #FFFFFF;
            border-bottom: 1px solid var(--border-light);
            padding: 0 32px;
            height: 62px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 20px;
            user-select: none;
        }

        .tf-topbar-left {
            display: flex;
            align-items: center;
            gap: 36px;
        }

        .tf-logo-wrap {
            display: flex;
            align-items: center;
            gap: 8px;
            text-decoration: none;
            cursor: default;
        }

        .tf-nav-links {
            display: flex;
            align-items: center;
            gap: 24px;
        }

        .tf-nav-item {
            font-size: 11.5px;
            font-weight: 700;
            letter-spacing: 0.6px;
            color: #64748B;
            text-transform: uppercase;
            padding: 20px 2px;
            border-bottom: 2px solid transparent;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            cursor: default;
        }

        .tf-nav-item.active {
            color: var(--dark-navy);
            border-bottom-color: var(--dark-navy);
        }

        .tf-nav-item.dev-lab {
            color: #9333EA;
        }

        .tf-topbar-right {
            display: flex;
            align-items: center;
            gap: 14px;
        }

        .tf-date-pill {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            background: #F8FAFC;
            border: 1px solid var(--border-light);
            border-radius: 999px;
            padding: 6px 14px;
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 0.4px;
            color: #475569;
        }

        .tf-lang-toggle {
            display: inline-flex;
            align-items: center;
            background: #F8FAFC;
            border: 1px solid var(--border-light);
            border-radius: 999px;
            padding: 2px;
            font-size: 11px;
            font-weight: 700;
        }

        .tf-lang-toggle span {
            padding: 4px 10px;
            border-radius: 999px;
            color: #64748B;
        }

        .tf-lang-toggle span.active {
            background: var(--dark-navy);
            color: #FFFFFF;
        }

        .tf-bell-btn {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            display: grid;
            place-items: center;
            color: #475569;
            font-size: 15px;
        }

        .tf-user-box {
            display: flex;
            align-items: center;
            gap: 10px;
            text-align: right;
        }

        .tf-user-name {
            font-size: 12px;
            font-weight: 700;
            color: var(--dark-navy);
            line-height: 1.2;
        }

        .tf-user-role {
            font-size: 10px;
            font-weight: 700;
            color: #94A3B8;
            letter-spacing: 0.5px;
            text-transform: uppercase;
        }

        .tf-avatar {
            width: 34px;
            height: 34px;
            border-radius: 50%;
            background: var(--dark-navy);
            color: #FFFFFF;
            font-size: 12px;
            font-weight: 700;
            display: grid;
            place-items: center;
            flex-shrink: 0;
        }

        /* =========================================================
           MAIN PAGE CONTAINER
        ========================================================= */
        .page-shell {
            max-width: 1460px;
            margin: 0 auto;
            padding: 20px 32px 0 32px;
        }

        /* =========================================================
           2. MODULE SWITCHER CARD (DECORATIVE / NON-FUNCTIONAL)
        ========================================================= */
        .module-bar-card {
            background: #FFFFFF;
            border: 1px solid var(--border-light);
            border-radius: 16px;
            padding: 14px 18px;
            margin-bottom: 16px;
            box-shadow: 0 1px 3px rgba(15, 23, 42, 0.03);
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            align-items: center;
            user-select: none;
        }

        .module-pill {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            padding: 8px 16px;
            border-radius: 10px;
            background: #F8FAFC;
            border: 1px solid #F1F5F9;
            color: #475569;
            font-size: 11.5px;
            font-weight: 700;
            letter-spacing: 0.4px;
            text-transform: uppercase;
            cursor: default;
        }

        .module-pill i {
            font-size: 13px;
            color: #94A3B8;
        }

        .module-pill.active {
            background: #0B1120;
            border-color: #0B1120;
            color: #FFFFFF;
            box-shadow: 0 2px 6px rgba(15, 23, 42, 0.16);
        }

        .module-pill.active i {
            color: #FFFFFF;
        }

        /* =========================================================
           3. SUB-MODULE TAB BAR (GREEN BOX AREA — FUNCTIONAL!)
        ========================================================= */
        .top-nav-card {
            background: #FFFFFF;
            border: 1px solid var(--border-light);
            border-radius: 14px;
            padding: 10px 18px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
            margin-bottom: 18px;
            box-shadow: 0 1px 2px rgba(0, 0, 0, 0.02);
        }

        .top-nav-left {
            display: flex;
            align-items: center;
            flex-wrap: wrap;
            gap: 6px;
        }

        .breadcrumb-label {
            font-size: 11.5px;
            font-weight: 700;
            letter-spacing: 0.6px;
            color: #94A3B8;
            text-transform: uppercase;
            padding-right: 14px;
            margin-right: 8px;
            border-right: 1px solid var(--border-light);
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .nav-pill-btn {
            border: none;
            background: transparent;
            font-size: 12.5px;
            font-weight: 600;
            padding: 7px 15px;
            border-radius: 10px;
            color: #64748B;
            transition: all 0.15s ease;
            display: inline-flex;
            align-items: center;
            gap: 7px;
            cursor: pointer;
        }

        .nav-pill-btn:hover {
            color: #0F172A;
            background: #F1F5F9;
        }

        .nav-pill-btn.active {
            background-color: var(--dark-navy);
            color: #FFFFFF;
            box-shadow: 0 1px 3px rgba(15, 23, 42, 0.15);
        }

        .nav-pill-btn.active .icon-currency {
            color: #10B981;
            font-weight: 800;
        }

        .nav-pill-btn .tab-badge {
            font-size: 10px;
            font-weight: 700;
            padding: 1px 6px;
            border-radius: 999px;
            background: #E2E8F0;
            color: #475569;
        }

        .nav-pill-btn.active .tab-badge {
            background: rgba(255, 255, 255, 0.18);
            color: #FFFFFF;
        }

        /* =========================================================
           4. CONTENT CARDS (MATCHING SCREENSHOT)
        ========================================================= */
        .bak-card {
            background: #FFFFFF;
            border: 1px solid var(--border-light);
            border-radius: 14px;
            padding: 20px 24px;
            margin-bottom: 18px;
            box-shadow: 0 1px 3px rgba(15, 23, 42, 0.03);
        }

        .bak-micro-label {
            font-size: 10.5px;
            font-weight: 700;
            letter-spacing: 0.6px;
            color: #94A3B8;
            text-transform: uppercase;
            margin-bottom: 4px;
            display: block;
        }

        .project-title-row {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .project-title-btn {
            background: transparent;
            border: none;
            padding: 0;
            font-size: 20px;
            font-weight: 700;
            color: #0F172A;
            letter-spacing: -0.3px;
            display: inline-flex;
            align-items: center;
            gap: 8px;
            cursor: pointer;
            text-align: left;
        }

        .project-title-btn:hover {
            color: var(--teal-accent);
        }

        .project-clear-btn {
            border: none;
            background: transparent;
            color: #94A3B8;
            font-size: 16px;
            padding: 2px 6px;
            border-radius: 6px;
            cursor: pointer;
            line-height: 1;
        }

        .project-clear-btn:hover {
            background: #F1F5F9;
            color: #475569;
        }

        .generated-row {
            display: flex;
            align-items: center;
            gap: 8px;
            margin-top: 6px;
            font-size: 11.5px;
            color: #64748B;
        }

        .generated-pill {
            background: var(--indigo-soft);
            color: var(--indigo-text);
            border: 1px solid #E0E7FF;
            border-radius: 999px;
            padding: 2px 10px;
            font-size: 11px;
            font-weight: 700;
            cursor: pointer;
            transition: background 0.15s;
        }

        .generated-pill:hover {
            background: #E0E7FF;
        }

        /* Header Controls (Year, Month, History, Preview, Generate BAK) */
        .bak-header-controls {
            display: flex;
            align-items: flex-end;
            gap: 10px;
            flex-wrap: wrap;
        }

        .ctrl-group label {
            display: block;
            font-size: 10px;
            font-weight: 700;
            color: #94A3B8;
            letter-spacing: 0.6px;
            text-transform: uppercase;
            margin-bottom: 4px;
        }

        .ctrl-select {
            height: 36px;
            border: 1px solid #E2E8F0;
            border-radius: 10px;
            padding: 0 28px 0 12px;
            font-size: 12.5px;
            font-weight: 600;
            color: #1E293B;
            background-color: #FFFFFF;
            cursor: pointer;
            outline: none;
        }

        .ctrl-select:focus {
            border-color: var(--teal-border);
        }

        .btn-history {
            height: 36px;
            background: var(--indigo-soft);
            border: 1px solid #DDD6FE;
            color: var(--indigo-text);
            border-radius: 10px;
            padding: 0 14px;
            font-size: 12.5px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
            transition: all 0.15s;
        }

        .btn-history:hover {
            background: #E0E7FF;
        }

        .btn-preview {
            height: 36px;
            background: #F8FAFC;
            border: 1px solid #E2E8F0;
            color: #334155;
            border-radius: 10px;
            padding: 0 14px;
            font-size: 12.5px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            cursor: pointer;
            transition: all 0.15s;
        }

        .btn-preview:hover {
            background: #F1F5F9;
            color: #0F172A;
        }

        .btn-generate-bak {
            height: 36px;
            background: var(--teal-btn);
            border: 1px solid var(--teal-btn);
            color: #FFFFFF;
            border-radius: 10px;
            padding: 0 16px;
            font-size: 12.5px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 7px;
            cursor: pointer;
            transition: all 0.15s;
        }

        .btn-generate-bak:hover {
            background: var(--teal-btn-hover);
            border-color: var(--teal-btn-hover);
        }

        /* Action Bar (Upload Konfirmasi Attendance + View/Edit Toggle) */
        .bak-action-bar {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 12px;
            margin-top: 16px;
            padding-bottom: 18px;
        }

        .btn-upload-att {
            background: #FFFFFF;
            border: 1px solid #B2DFDB;
            color: #3D8B82;
            border-radius: 10px;
            padding: 7px 14px;
            font-size: 12px;
            font-weight: 600;
            display: inline-flex;
            align-items: center;
            gap: 7px;
            cursor: pointer;
            transition: all 0.15s;
        }

        .btn-upload-att:hover {
            background: #F0FDFA;
            border-color: var(--teal-border);
        }

        .mode-segmented {
            display: inline-flex;
            border: 1px solid var(--border-light);
            border-radius: 10px;
            background: #F8FAFC;
            padding: 2px;
        }

        .mode-seg-btn {
            border: none;
            background: transparent;
            color: #64748B;
            font-size: 12px;
            font-weight: 600;
            padding: 5px 12px;
            border-radius: 8px;
            display: inline-flex;
            align-items: center;
            gap: 5px;
            cursor: pointer;
            transition: all 0.15s;
        }

        .mode-seg-btn.active {
            background: #FFFFFF;
            color: #0F172A;
            box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
        }

        /* Form Rows (View & Edit Mode) */
        .bak-form-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 12px 48px;
        }

        .bak-field-row {
            display: grid;
            grid-template-columns: 185px 1fr;
            align-items: center;
            gap: 12px;
        }

        .bak-field-label {
            font-size: 12px;
            font-weight: 500;
            color: #64748B;
        }

        .bak-field-value {
            background: #F8FAFC;
            border: 1px solid transparent;
            border-radius: 8px;
            padding: 7px 14px;
            font-size: 12.5px;
            font-weight: 500;
            color: #1E293B;
            min-height: 34px;
            display: flex;
            align-items: center;
        }

        .bak-field-value.is-empty {
            color: #94A3B8;
        }

        .bak-field-input {
            width: 100%;
            background: #FFFFFF;
            border: 1px solid #CBD5E1;
            border-radius: 8px;
            padding: 6px 12px;
            font-size: 12.5px;
            font-weight: 500;
            color: #0F172A;
            min-height: 34px;
            outline: none;
            transition: border-color 0.15s, box-shadow 0.15s;
        }

        .bak-field-input:focus {
            border-color: var(--teal-border);
            box-shadow: 0 0 0 3px rgba(20, 184, 166, 0.12);
        }

        .bak-section-divider {
            border: none;
            border-top: 1px solid #F1F5F9;
            margin: 18px 0;
        }

        .bak-sub-title {
            font-size: 11px;
            font-weight: 700;
            letter-spacing: 0.6px;
            color: var(--teal-accent);
            text-transform: uppercase;
            margin-bottom: 12px;
        }

        /* =========================================================
           5. LINES TABLE CARD (MATCHING SCREENSHOT)
        ========================================================= */
        .lines-card {
            background: #FFFFFF;
            border: 1px solid var(--border-light);
            border-radius: 14px;
            overflow: hidden;
            box-shadow: 0 1px 3px rgba(15, 23, 42, 0.03);
        }

        .lines-card-header {
            padding: 14px 22px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            border-bottom: 1px solid #F1F5F9;
        }

        .lines-title-group {
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .dot-green {
            width: 7px;
            height: 7px;
            border-radius: 50%;
            background: #10B981;
            display: inline-block;
        }

        .lines-title {
            font-size: 13.5px;
            font-weight: 700;
            color: #0F172A;
        }

        .lines-divider {
            color: #CBD5E1;
            font-weight: 300;
        }

        .badge-items {
            background: #CCFBF1;
            color: #0F766E;
            font-size: 11px;
            font-weight: 700;
            padding: 3px 10px;
            border-radius: 999px;
        }

        .badge-mode {
            background: #F1F5F9;
            color: #64748B;
            font-size: 11px;
            font-weight: 600;
            padding: 3px 10px;
            border-radius: 999px;
        }

        .badge-currency {
            background: #F8FAFC;
            border: 1px solid #E2E8F0;
            color: #475569;
            font-size: 11px;
            font-weight: 700;
            padding: 4px 12px;
            border-radius: 999px;
        }

        .lines-table-wrap {
            overflow-x: auto;
        }

        table.lines-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
            font-variant-numeric: tabular-nums;
        }

        table.lines-table thead th {
            background: #FFFFFF;
            color: #475569;
            font-size: 11px;
            font-weight: 700;
            padding: 11px 14px;
            border-bottom: 1.5px solid #2DD4BF;
            border-right: 1px solid #E2E8F0;
            white-space: nowrap;
            vertical-align: middle;
        }

        table.lines-table thead th:last-child {
            border-right: none;
        }

        table.lines-table thead th.th-num {
            text-align: right;
        }

        table.lines-table thead th.th-gap {
            background: #FEF3C7;
            color: #B45309;
            text-align: right;
            line-height: 1.25;
        }

        table.lines-table thead th.th-gap small {
            display: block;
            font-size: 10px;
            font-weight: 600;
            color: #D97706;
        }

        table.lines-table tbody td {
            padding: 11px 14px;
            border-bottom: 1px solid #F1F5F9;
            color: #1E293B;
            vertical-align: middle;
            white-space: nowrap;
        }

        table.lines-table tbody tr:hover {
            background: #F8FAFC;
        }

        table.lines-table tbody td.td-num {
            text-align: right;
            font-weight: 600;
        }

        table.lines-table tbody td.td-forecast {
            text-align: right;
            font-weight: 700;
            color: #0284C7;
        }

        table.lines-table tbody td.td-actual {
            text-align: right;
            font-weight: 700;
            color: #0F766E;
        }

        table.lines-table tbody td.td-gap-pos {
            text-align: right;
            font-weight: 700;
            color: #16A34A;
        }

        table.lines-table tbody td.td-gap-neg {
            text-align: right;
            font-weight: 700;
            color: #DC2626;
        }

        table.lines-table tbody td.td-gap-zero {
            text-align: right;
            font-weight: 600;
            color: #94A3B8;
        }

        table.lines-table tbody td.td-muted {
            color: #94A3B8;
        }

        table.lines-table tfoot td {
            background: #F8FAFC;
            padding: 12px 14px;
            font-weight: 700;
            border-top: 1.5px solid #E2E8F0;
            color: #0F172A;
            white-space: nowrap;
        }

        .tbl-inline-input {
            width: 86px;
            text-align: right;
            border: 1px solid #CBD5E1;
            border-radius: 6px;
            padding: 3px 7px;
            font-size: 12px;
            font-weight: 600;
            color: #0F172A;
            background: #FFFFFF;
        }

        .tbl-inline-text {
            width: 140px;
            border: 1px solid #CBD5E1;
            border-radius: 6px;
            padding: 3px 7px;
            font-size: 11.5px;
            color: #0F172A;
            background: #FFFFFF;
        }

        /* =========================================================
           6. OTHER TABS (ACTUAL VS ACCRUAL, INPUT DATA, LIBRARY BAK)
        ========================================================= */
        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 14px;
            margin-bottom: 18px;
        }

        .kpi-card {
            background: #FFFFFF;
            border: 1px solid var(--border-light);
            border-radius: 14px;
            padding: 16px 20px;
            box-shadow: 0 1px 2px rgba(15, 23, 42, 0.02);
        }

        .kpi-label {
            font-size: 10.5px;
            font-weight: 700;
            letter-spacing: 0.6px;
            color: #64748B;
            text-transform: uppercase;
            margin-bottom: 6px;
        }

        .kpi-val {
            font-size: 20px;
            font-weight: 800;
            color: #0F172A;
            font-variant-numeric: tabular-nums;
        }

        .kpi-sub {
            font-size: 11.5px;
            color: #64748B;
            margin-top: 4px;
        }

        .sub-pill-bar {
            display: inline-flex;
            gap: 6px;
            background: #F1F5F9;
            padding: 4px;
            border-radius: 10px;
            margin-bottom: 16px;
        }

        .sub-pill-btn {
            border: none;
            background: transparent;
            padding: 6px 14px;
            border-radius: 8px;
            font-size: 12px;
            font-weight: 600;
            color: #64748B;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
        }

        .sub-pill-btn.active {
            background: #FFFFFF;
            color: #0F172A;
            box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
        }

        .drop-zone {
            border: 2px dashed #CBD5E1;
            border-radius: 12px;
            padding: 28px 20px;
            text-align: center;
            background: #F8FAFC;
            cursor: pointer;
            transition: all 0.15s;
        }

        .drop-zone:hover,
        .drop-zone.dragover {
            border-color: var(--teal-border);
            background: #F0FDFA;
        }

        .status-badge {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            font-size: 11px;
            font-weight: 700;
            padding: 3px 10px;
            border-radius: 999px;
        }

        .status-approved { background: #DCFCE7; color: #15803D; }
        .status-generated { background: #E0E7FF; color: #4338CA; }
        .status-review { background: #FEF3C7; color: #B45309; }
        .status-draft { background: #F1F5F9; color: #475569; }

        /* Library BAK Sidebar Layout (sesuai gambar referensi) */
        .lib-layout {
            display: flex;
            gap: 24px;
            align-items: flex-start;
        }

        .lib-sidebar {
            width: 245px;
            flex-shrink: 0;
            display: flex;
            flex-direction: column;
            gap: 4px;
        }

        .lib-sidebar-group {
            font-size: 10.5px;
            font-weight: 700;
            letter-spacing: 0.7px;
            color: #94A3B8;
            text-transform: uppercase;
            padding: 6px 12px 6px 12px;
        }

        .lib-side-btn {
            width: 100%;
            border: none;
            background: transparent;
            text-align: left;
            padding: 9px 14px;
            border-radius: 10px;
            font-size: 12.5px;
            font-weight: 500;
            color: #64748B;
            display: flex;
            align-items: center;
            gap: 9px;
            cursor: pointer;
            transition: all 0.15s ease;
        }

        .lib-side-btn:hover {
            background: #F1F5F9;
            color: #0F172A;
        }

        .lib-side-btn.active {
            background: #FFF1F2;
            color: #BE123C;
            font-weight: 600;
        }

        .lib-content {
            flex: 1;
            min-width: 0;
        }

        @media (max-width: 992px) {
            .lib-layout { flex-direction: column; }
            .lib-sidebar { width: 100%; }
        }

        /* Excel-style Spreadsheet Grid Table (untuk Input Telco) */
        table.excel-grid-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
            font-variant-numeric: tabular-nums;
            background: #FFFFFF;
        }

        table.excel-grid-table thead th {
            background: #F8FAFC;
            color: #0F172A;
            font-size: 11px;
            font-weight: 800;
            letter-spacing: 0.3px;
            padding: 7px 10px;
            border: 1px solid #94A3B8;
            text-align: center;
            white-space: nowrap;
        }

        table.excel-grid-table tbody td {
            border: 1px solid #CBD5E1;
            padding: 0;
            vertical-align: middle;
            height: 30px;
        }

        table.excel-grid-table tbody td.excel-rownum {
            background: #F8FAFC;
            color: #64748B;
            font-weight: 600;
            text-align: center;
            padding: 0 8px;
            width: 42px;
        }

        .excel-cell-input {
            width: 100%;
            height: 30px;
            border: none;
            background: transparent;
            padding: 4px 8px;
            font-size: 12px;
            color: #0F172A;
            outline: none;
            font-family: inherit;
        }

        .excel-cell-input:focus {
            background: #F0FDFA;
            box-shadow: inset 0 0 0 2px #0D9488;
        }

        .excel-cell-input.num {
            text-align: right;
        }

        table.excel-grid-table tfoot td {
            background: #F8FAFC;
            border: 1px solid #CBD5E1;
            padding: 7px 10px;
            font-weight: 700;
            color: #0F172A;
        }

        /* Toast notification */
        .tf-toast {
            position: fixed;
            bottom: 24px;
            right: 24px;
            background: #0F172A;
            color: #FFFFFF;
            padding: 12px 18px;
            border-radius: 12px;
            font-size: 12.5px;
            font-weight: 600;
            box-shadow: 0 10px 25px rgba(15, 23, 42, 0.25);
            display: none;
            align-items: center;
            gap: 10px;
            z-index: 2000;
        }

        @media (max-width: 992px) {
            .bak-form-grid { grid-template-columns: 1fr; }
            .kpi-grid { grid-template-columns: repeat(2, 1fr); }
            .tf-nav-links { display: none; }
        }
    </style>
</head>
<body>

    <!-- =========================================================
         RED BOX 1: TOP HEADER BAR (NON-FUNCTIONAL / STATIC)
    ========================================================= -->
    <header class="tf-topbar">
        <div class="tf-topbar-left">
            <!-- Tombol Kembali ke Menu -->
            <a href="index.php?page=portal" class="btn-preview" style="text-decoration: none; height: 34px; font-size: 12px; font-weight: 700;">
                <i class="bi bi-arrow-left"></i> Kembali ke Menu
            </a>

            <nav class="tf-nav-links">
                <span class="tf-nav-item">DASHBOARD</span>
                <span class="tf-nav-item active">MODULES <i class="bi bi-chevron-down" style="font-size: 9px;"></i></span>
                <span class="tf-nav-item">SETTINGS</span>
                <span class="tf-nav-item">ABOUT</span>
                <span class="tf-nav-item dev-lab"><i class="bi bi-eyedropper"></i> DEV LAB</span>
            </nav>
        </div>

        <div class="tf-topbar-right">
            <div class="tf-date-pill">
                <i class="bi bi-calendar3 text-muted"></i>
                <span>THU, DEC 3, 2026</span>
            </div>
            <div class="tf-lang-toggle">
                <span>ID</span>
                <span class="active">EN</span>
            </div>
            <div class="tf-bell-btn">
                <i class="bi bi-bell"></i>
            </div>
            <div class="tf-user-box">
                <div>
                    <div class="tf-user-name">Ivan Rajendriya Ahmad</div>
                    <div class="tf-user-role">ADMIN</div>
                </div>
                <div class="tf-avatar">IR</div>
            </div>
        </div>
    </header>

    <div class="page-shell">

        <!-- =========================================================
             RED BOX 2: MODULE BAR (NON-FUNCTIONAL / STATIC)
        ========================================================= -->
        <div class="module-bar-card">
            <span class="module-pill"><i class="bi bi-bar-chart-line"></i> PL SUMMARY</span>
            <span class="module-pill"><i class="bi bi-check-circle"></i> PL ACTUAL</span>
            <span class="module-pill"><i class="bi bi-journal-text"></i> PL BUDGET</span>
            <span class="module-pill"><i class="bi bi-graph-up-arrow"></i> PL FORECAST</span>
            <span class="module-pill"><i class="bi bi-activity"></i> REVENUE ANALYSIS</span>
            <span class="module-pill"><i class="bi bi-tag"></i> RATE CARDS</span>
            <span class="module-pill active"><i class="bi bi-lightning-charge-fill"></i> AUTOMATION BAK</span>
            <span class="module-pill"><i class="bi bi-clock-history"></i> OVERTIME MANAGEMENT</span>
            <span class="module-pill"><i class="bi bi-people"></i> MANPOWER PLANNING</span>
        </div>

        <!-- =========================================================
             GREEN BOX: SUB-MODULE TAB BAR (FUNCTIONAL!)
        ========================================================= -->
        <div class="top-nav-card">
            <div class="top-nav-left">
                <div class="breadcrumb-label">
                    AUTOMATION BAK <i class="bi bi-chevron-right" style="font-size: 10px;"></i>
                </div>
                <button type="button" class="nav-pill-btn active" id="tabBtnInput" onclick="switchBakTab('input')">
                    <i class="bi bi-pencil-square"></i> Input Data
                </button>
                <button type="button" class="nav-pill-btn" id="tabBtnRevenue" onclick="switchBakTab('revenue')">
                    <span class="icon-currency">$</span> Revenue
                </button>
                <button type="button" class="nav-pill-btn" id="tabBtnAccrual" onclick="switchBakTab('accrual')">
                    <i class="bi bi-link-45deg" style="font-size: 15px;"></i> Actual vs Accrual
                </button>
                <button type="button" class="nav-pill-btn" id="tabBtnLibrary" onclick="switchBakTab('library')">
                    <i class="bi bi-folder2-open"></i> Library BAK
                    <span class="tab-badge" id="libraryCountBadge">5</span>
                </button>
            </div>
        </div>

        <!-- =========================================================
             TAB 1: $ REVENUE (MATCHING SCREENSHOT)
        ========================================================= -->
        <div id="tabPanelRevenue">
            <!-- Header & Acceptance Card -->
            <div class="bak-card">
                <div class="d-flex justify-content-between align-items-start flex-wrap gap-3">
                    <div>
                        <span class="bak-micro-label">JOB CODE / PROJECT</span>
                        <div class="project-title-row">
                            <button type="button" class="project-title-btn" onclick="openProjectSelector()" title="Klik untuk ganti Job Code / Project">
                                <span id="activeProjectTitle">[031102] Panasonic — Inhealth Tower</span>
                            </button>
                            <button type="button" class="project-clear-btn" onclick="openProjectSelector()" title="Ganti Project">
                                &times;
                            </button>
                        </div>
                        <div class="generated-row">
                            <span>Generated:</span>
                            <button type="button" class="generated-pill" onclick="openHistoryModal()">
                                <span id="generatedLatestLabel">Sep 2026 (7)</span>
                            </button>
                        </div>
                    </div>

                    <div class="bak-header-controls">
                        <div class="ctrl-group">
                            <label for="revServiceSelect">TYPE OF SERVICE (BAK)</label>
                            <select id="revServiceSelect" class="ctrl-select" onchange="onRevenueServiceChange(this.value)" style="min-width: 195px;"></select>
                        </div>
                        <div class="ctrl-group">
                            <label for="revYearSelect">YEAR</label>
                            <select id="revYearSelect" class="ctrl-select" onchange="onPeriodChange()">
                                <option value="2025">2025</option>
                                <option value="2026" selected>2026</option>
                                <option value="2027">2027</option>
                            </select>
                        </div>
                        <div class="ctrl-group">
                            <label for="revMonthSelect">MONTH</label>
                            <select id="revMonthSelect" class="ctrl-select" onchange="onPeriodChange()">
                                <option value="Jan">Jan</option>
                                <option value="Feb">Feb</option>
                                <option value="Mar">Mar</option>
                                <option value="Apr">Apr</option>
                                <option value="May">May</option>
                                <option value="Jun">Jun</option>
                                <option value="Jul">Jul</option>
                                <option value="Aug">Aug</option>
                                <option value="Sep">Sep</option>
                                <option value="Oct">Oct</option>
                                <option value="Nov">Nov</option>
                                <option value="Dec" selected>Dec</option>
                            </select>
                        </div>
                        <button type="button" class="btn-history" onclick="openHistoryModal()">
                            <i class="bi bi-clock-history"></i> History (<span id="historyCountNum">7</span>)
                        </button>
                        <button type="button" class="btn-preview" onclick="openPreviewModal()">
                            <i class="bi bi-eye"></i> Preview
                        </button>
                        <button type="button" class="btn-generate-bak" onclick="generateBakNow()">
                            <i class="bi bi-file-earmark-check"></i> Generate BAK
                        </button>
                    </div>
                </div>

                <!-- Action Bar: Upload Attendance + View/Edit Toggle -->
                <div class="bak-action-bar pb-0">
                    <div class="d-flex align-items-center gap-2 flex-wrap">
                        <button type="button" class="btn-upload-att" onclick="openUploadModal()">
                            <i class="bi bi-cloud-arrow-up"></i> Upload Konfirmasi Attendance
                        </button>
                        <span class="text-muted" style="font-size: 11.5px;" id="attendanceFileStatus">Attendance Upload (optional)</span>
                    </div>

                    <div class="mode-segmented">
                        <button type="button" class="mode-seg-btn active" id="btnViewMode" onclick="setFormMode('view')">
                            <i class="bi bi-eye"></i> View
                        </button>
                        <button type="button" class="mode-seg-btn" id="btnEditMode" onclick="setFormMode('edit')">
                            <i class="bi bi-pencil"></i> Edit
                        </button>
                    </div>
                </div>
            </div>

            <!-- Lines Table Card -->
            <div class="lines-card">
                <div class="lines-card-header">
                    <div class="lines-title-group">
                        <span class="dot-green"></span>
                        <span class="lines-title">Lines</span>
                        <span class="lines-divider">|</span>
                        <span class="badge-items" id="linesItemCount">22 items</span>
                        <span class="badge-mode" id="linesModeBadge">View Mode</span>
                    </div>
                    <span class="badge-currency" id="linesCurrencyBadge">IDR</span>
                </div>

                <div class="lines-table-wrap">
                    <table class="lines-table">
                        <thead>
                            <tr>
                                <th>Category</th>
                                <th>Item</th>
                                <th class="th-num">Unit Price</th>
                                <th class="th-num">Forecast Amount</th>
                                <th class="th-num">Qty</th>
                                <th>Unit</th>
                                <th class="th-num">Actual Amount</th>
                                <th class="th-gap">Gap<small>(Forecast vs Actual)</small></th>
                                <th>Variance Reason</th>
                                <th>Variance Details</th>
                                <th>Notes</th>
                            </tr>
                        </thead>
                        <tbody id="linesTableBody"></tbody>
                        <tfoot id="linesTableFoot"></tfoot>
                    </table>
                </div>
                <!-- Bottom Summary Panel (sesuai gambar) -->
                <div id="revenueSummaryBox" style="padding: 18px 24px; border-top: 1px solid #E2E8F0; background: #FFFFFF;"></div>
            </div>
        </div>

        <!-- =========================================================
             TAB 2: ACTUAL VS ACCRUAL
        ========================================================= -->
        <div id="tabPanelAccrual" style="display: none;">
            <div class="bak-card">
                <div class="d-flex justify-content-between align-items-center flex-wrap gap-3">
                    <div>
                        <span class="bak-micro-label">RECONCILIATION · PL FORECAST VS ACTUAL BAK</span>
                        <h5 class="fw-bold mb-1 text-dark" id="accrualProjectHeader">[031102] Panasonic — Inhealth Tower · Dec 2026</h5>
                        <p class="text-muted mb-0" style="font-size: 12px;">Perbandingan nilai Accrual (PL Forecast TransFORCE) terhadap Realisasi Penagihan Aktual (BAK).</p>
                    </div>
                    <div class="d-flex align-items-center gap-2">
                        <button type="button" class="btn-preview" onclick="exportAccrualCsv()">
                            <i class="bi bi-download"></i> Export CSV
                        </button>
                    </div>
                </div>
            </div>

            <div class="kpi-grid" id="accrualKpiGrid"></div>

            <div class="lines-card">
                <div class="lines-card-header">
                    <div class="lines-title-group">
                        <span class="dot-green"></span>
                        <span class="lines-title">Accrual vs Actual Breakdown</span>
                        <span class="lines-divider">|</span>
                        <span class="badge-items" id="accrualCountBadge">22 items</span>
                    </div>
                    <span class="badge-currency">IDR</span>
                </div>
                <div class="lines-table-wrap">
                    <table class="lines-table">
                        <thead>
                            <tr>
                                <th>Category</th>
                                <th>Item</th>
                                <th class="th-num">Accrual / Forecast</th>
                                <th class="th-num">Actual BAK</th>
                                <th class="th-gap">Variance<small>(Actual - Accrual)</small></th>
                                <th class="th-num">Variance %</th>
                                <th>Status</th>
                                <th>Variance Reasons</th>
                            </tr>
                        </thead>
                        <tbody id="accrualTableBody"></tbody>
                    </table>
                </div>
            </div>
        </div>

        <!-- =========================================================
             TAB 3: INPUT DATA (SESUAI GAMBAR + FORMAT HC MANAGEMENT.XLSX)
        ========================================================= -->
        <div id="tabPanelInput" style="display: none;">
            <!-- Header Card (Hanya sesuai gambar yang diinput) -->
            <div class="bak-card">
                <div class="d-flex justify-content-between align-items-start flex-wrap gap-3">
                    <div>
                        <span class="bak-micro-label">JOB CODE / PROJECT</span>
                        <div class="project-title-row">
                            <button type="button" class="project-title-btn" onclick="openProjectSelector()" title="Klik untuk ganti Job Code / Project">
                                <span id="inActiveProjectTitle">[031102] Panasonic — Inhealth Tower</span>
                            </button>
                            <button type="button" class="project-clear-btn" onclick="openProjectSelector()" title="Ganti Project">
                                &times;
                            </button>
                        </div>
                        <div class="generated-row">
                            <span>Generated:</span>
                            <button type="button" class="generated-pill" onclick="openHistoryModal()">
                                <span id="inGeneratedLatestLabel">Sep 2026 (7)</span>
                            </button>
                        </div>
                    </div>

                    <div class="bak-header-controls">
                        <div class="ctrl-group">
                            <label for="inYearSelect">YEAR</label>
                            <select id="inYearSelect" class="ctrl-select" onchange="syncPeriodFromInput()">
                                <option value="2025">2025</option>
                                <option value="2026" selected>2026</option>
                                <option value="2027">2027</option>
                            </select>
                        </div>
                        <div class="ctrl-group">
                            <label for="inServiceSelect">TYPE OF SERVICE (BAK)</label>
                            <select id="inServiceSelect" class="ctrl-select" onchange="onInputServiceChange(this.value)" style="min-width: 195px;"></select>
                        </div>
                        <div class="ctrl-group">
                            <label for="inMonthSelect">MONTH</label>
                            <select id="inMonthSelect" class="ctrl-select" onchange="syncPeriodFromInput()">
                                <option value="Jan">Jan</option>
                                <option value="Feb">Feb</option>
                                <option value="Mar">Mar</option>
                                <option value="Apr">Apr</option>
                                <option value="May">May</option>
                                <option value="Jun">Jun</option>
                                <option value="Jul">Jul</option>
                                <option value="Aug">Aug</option>
                                <option value="Sep">Sep</option>
                                <option value="Oct">Oct</option>
                                <option value="Nov">Nov</option>
                                <option value="Dec" selected>Dec</option>
                            </select>
                        </div>
                        <button type="button" class="btn-history" onclick="openHistoryModal()">
                            <i class="bi bi-clock-history"></i> History ( <span id="inHistoryCountNum">7</span> )
                        </button>
                        <button type="button" class="btn-preview" onclick="openPreviewModal()">
                            <i class="bi bi-eye"></i> Preview
                        </button>
                        <button type="button" class="btn-generate-bak" onclick="generateBakNow()">
                            <i class="bi bi-file-earmark-check"></i> Generate BAK
                        </button>
                    </div>
                </div>

                <div class="bak-action-bar pb-0">
                    <div class="d-flex align-items-center gap-2 flex-wrap">
                        <button type="button" class="btn-upload-att" onclick="openUploadModal()">
                            <i class="bi bi-cloud-arrow-up"></i> Upload Konfirmasi Attendance
                        </button>
                        <span class="text-muted" style="font-size: 11.5px;" id="inAttendanceFileStatus">Attendance Upload (optional)</span>
                    </div>

                    <div class="mode-segmented">
                        <button type="button" class="mode-seg-btn active" id="inBtnViewMode" onclick="setInputHcMode('view')">
                            <i class="bi bi-eye"></i> View
                        </button>
                        <button type="button" class="mode-seg-btn" id="inBtnEditMode" onclick="setInputHcMode('edit')">
                            <i class="bi bi-pencil"></i> Edit
                        </button>
                    </div>
                </div>
            </div>

            <!-- Sub-Tab Input Data (Dinamis dari Additional Support File Master) -->
            <div class="top-nav-card" style="margin-bottom: 14px; padding: 8px 14px;">
                <div class="top-nav-left" id="inputSubTabBar"></div>
                <button type="button" class="btn-generate-bak" style="height: 32px; font-size: 12px;" onclick="submitInputDataToRevenue()" title="Submit perubahan Input Data agar terefleksi ke tab $ Revenue">
                    <i class="bi bi-check2-circle"></i> Submit
                </button>
            </div>

            <!-- SUB-TAB 1: DATABASE HC (Format Data HC Management.xlsx) -->
            <div id="inputSubPanelHc">
                <div class="lines-card">
                    <div class="lines-card-header">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">HC Management</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="hcStaffCount">15 staff</span>
                            <span class="badge-mode" id="hcModeBadge">View Mode</span>
                        </div>
                        <span class="badge-currency">IDR</span>
                    </div>
                    <div class="lines-table-wrap">
                        <table class="lines-table" id="hcManagementTable">
                            <thead>
                                <tr style="background: #FEF2F2; font-size: 10.5px; color: #DC2626;">
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">Source:</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626;">HC Management</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626; text-align: right;">Workforce</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626; text-align: right; white-space: normal; min-width: 135px;">Logic<br><span style="font-weight: 500;">(Total Staff Work/Total Working Days in a Month)</span></th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626; text-align: right;">Standart Cost</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626; text-align: right; white-space: normal; min-width: 110px;">Logic<br><span style="font-weight: 500;">(Rate*Unit Price)</span></th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626; text-align: center;">Manual Select</th>
                                    <th style="border-bottom: 1px solid #FECACA; color: #DC2626; white-space: normal; min-width: 155px;">Logic<br><span style="font-weight: 500;">(Opsi jika tanggal resign sudah terlewat tidak perlu ditampilkan)</span></th>
                                </tr>
                                <tr>
                                    <th>No.</th>
                                    <th>NIK</th>
                                    <th>Name</th>
                                    <th>Position</th>
                                    <th>Language</th>
                                    <th>Channel</th>
                                    <th>Employee Status</th>
                                    <th>Join Date</th>
                                    <th>Last Working Day</th>
                                    <th class="th-num">Working Days</th>
                                    <th class="th-num">Rate</th>
                                    <th class="th-num">Unit Price</th>
                                    <th class="th-num">Counting Price</th>
                                    <th class="text-center">Billable Staff</th>
                                    <th>Remarks</th>
                                </tr>
                            </thead>
                            <tbody id="hcTableBody"></tbody>
                            <tfoot id="hcTableFoot"></tfoot>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SUB-TAB 2: TELCO (FORMAT EXCEL MANUAL INPUT, CTRL+V PASTE & IMPORT EXCEL + PREVIEW) -->
            <div id="inputSubPanelTelco" style="display: none;">
                <div class="lines-card mb-3">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Telco</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="telcoRowCountBadge">1 rows</span>
                        </div>
                        <div class="d-flex align-items-center gap-2 flex-wrap">
                            <input type="file" id="telcoExcelInput" accept=".xlsx,.xls,.csv" style="display: none;" onchange="importTelcoExcel(this)">
                            <button type="button" class="btn-upload-att" style="height: 32px; font-size: 12px;" onclick="document.getElementById('telcoExcelInput').click()">
                                <i class="bi bi-file-earmark-excel"></i> Import Excel
                            </button>
                            <button type="button" class="btn-generate-bak" style="height: 32px; font-size: 12px;" onclick="addTelcoRow()">
                                <i class="bi bi-plus-lg"></i> Tambah Baris
                            </button>
                        </div>
                    </div>
                    <div class="lines-table-wrap">
                        <table class="excel-grid-table">
                            <thead>
                                <tr>
                                    <th style="width: 42px;">#</th>
                                    <th>ACCOUNT</th>
                                    <th>DATE</th>
                                    <th>TIME</th>
                                    <th>ANI</th>
                                    <th>EXT</th>
                                    <th>DESTINATION</th>
                                    <th>DURATION</th>
                                    <th>AMOUNT</th>
                                    <th style="width: 46px;">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="telcoTableBody"></tbody>
                            <tfoot id="telcoTableFoot"></tfoot>
                        </table>
                    </div>
                </div>

                <!-- Preview Data Telco di bawah tabel input -->
                <div class="lines-card">
                    <div class="lines-card-header">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Preview Data Telco</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="telcoPreviewCountBadge">1 rows</span>
                        </div>
                        <span class="badge-currency">IDR</span>
                    </div>
                    <div class="lines-table-wrap">
                        <table class="lines-table">
                            <thead>
                                <tr>
                                    <th style="width: 50px;">No.</th>
                                    <th>ACCOUNT</th>
                                    <th>DATE</th>
                                    <th>TIME</th>
                                    <th>ANI</th>
                                    <th>EXT</th>
                                    <th>DESTINATION</th>
                                    <th class="th-num">DURATION</th>
                                    <th class="th-num">AMOUNT</th>
                                </tr>
                            </thead>
                            <tbody id="telcoPreviewBody"></tbody>
                            <tfoot id="telcoPreviewFoot"></tfoot>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SUB-TAB 3: TRAFFIC WABA (QUOTATION SUMMARY + MULTI-SHEET OUTBOUND/INBOUND RAW DATA) -->
            <div id="inputSubPanelWaba" style="display: none;">
                <!-- Bagian 1: Format Quotation / Pricing Summary -->
                <div class="lines-card mb-3">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Traffic WABA — Quotation &amp; Summary</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="wabaQuoteCountBadge">7 items</span>
                        </div>
                        <div class="d-flex align-items-center gap-2">
                            <button type="button" class="btn-generate-bak" style="height: 30px; font-size: 12px;" onclick="addWabaQuoteRow()">
                                <i class="bi bi-plus-lg"></i> Tambah Item
                            </button>
                            <span class="badge-currency">IDR</span>
                        </div>
                    </div>
                    <div class="lines-table-wrap">
                        <table class="excel-grid-table">
                            <thead>
                                <tr>
                                    <th style="width: 46px;">No</th>
                                    <th style="text-align: left;">Item List</th>
                                    <th style="width: 145px;">Unit Price</th>
                                    <th style="width: 145px;">Qty</th>
                                    <th style="width: 165px;">Amount</th>
                                    <th style="width: 46px;">Aksi</th>
                                </tr>
                            </thead>
                            <tbody id="wabaQuoteBody"></tbody>
                            <tfoot id="wabaQuoteFoot"></tfoot>
                        </table>
                    </div>
                </div>

                <!-- Bagian 2: Raw Data Traffic WABA (Multi-Sheet OUTBOUND & INBOUND) -->
                <div class="lines-card">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Raw Data Traffic WABA</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="wabaRawCountBadge">4 rows</span>
                            <span class="badge-mode">Auto-hitung langsung dari Raw Data (tanpa perlu Pivot)</span>
                        </div>
                        <div class="d-flex align-items-center gap-2 flex-wrap">
                            <input type="file" id="wabaExcelInput" accept=".xlsx,.xls,.csv" style="display: none;" onchange="importWabaRawExcel(this)">
                            <button type="button" class="btn-upload-att" style="height: 30px; font-size: 12px;" onclick="document.getElementById('wabaExcelInput').click()">
                                <i class="bi bi-file-earmark-excel"></i> Import Excel
                            </button>
                            <button type="button" class="btn-generate-bak" style="height: 30px; font-size: 12px;" onclick="addWabaRawRow()">
                                <i class="bi bi-plus-lg"></i> Tambah Baris
                            </button>
                            <button type="button" class="btn-preview text-danger" style="height: 30px; padding: 0 10px; font-size: 11.5px;" onclick="clearWabaRawRows()" title="Kosongkan raw data sheet aktif">
                                <i class="bi bi-arrow-counterclockwise"></i> Reset
                            </button>
                        </div>
                    </div>
                    <!-- Sheet Switcher: OUTBOUND | INBOUND -->
                    <div class="px-3 py-2 border-bottom bg-light d-flex align-items-center gap-2 flex-wrap" id="wabaSheetTabs"></div>
                    <div class="lines-table-wrap">
                        <table class="excel-grid-table">
                            <thead id="wabaRawHead"></thead>
                            <tbody id="wabaRawBody"></tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SUB-TAB SYNC FROM TRANSFORCE (Database HC, Schedule, Rooster) -->
            <div id="inputSubPanelSync" style="display: none;">
                <div class="bak-card text-center py-5">
                    <div class="mx-auto mb-3" style="width: 48px; height: 48px; border-radius: 50%; background: #EEF2FF; display: grid; place-items: center; color: #4F46E5; font-size: 20px;">
                        <i class="bi bi-arrow-repeat"></i>
                    </div>
                    <h6 class="fw-bold text-dark mb-1" id="syncPanelTitle">Database HC</h6>
                    <p class="text-muted mb-0" style="font-size: 13px;">Sync From TransForce (Workforce Modul)</p>
                </div>
            </div>

            <!-- SUB-TAB KHUSUS: OVERTIME (INPUT MANUAL + ATTACH FILE + PREVIEW) -->
            <div id="inputSubPanelOvertime" style="display: none;">
                <div class="lines-card mb-3">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Unique Overview</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="otRowCountBadge">0 rows</span>
                            <span class="badge-mode" id="otModeBadge">Format Dinamis</span>
                        </div>
                        <div class="d-flex align-items-center gap-2 flex-wrap">
                            <div class="mode-segmented">
                                <button type="button" class="mode-seg-btn active" id="otBtnManual" onclick="setOvertimeMode('manual')">
                                    <i class="bi bi-table"></i> Input Tabel / Paste
                                </button>
                                <button type="button" class="mode-seg-btn" id="otBtnAttach" onclick="setOvertimeMode('attach')">
                                    <i class="bi bi-paperclip"></i> Attach File
                                </button>
                            </div>
                            <input type="file" id="otExcelInput" accept=".xlsx,.xls,.csv" style="display: none;" onchange="importOvertimeExcel(this)">
                            <button type="button" class="btn-outline-soft" id="otBtnSyncBackend" style="height: 30px; font-size: 12px; border-color:#0D9488; color:#0F766E;" onclick="syncOvertimeFromBackendModel()" title="Ambil data ter-freeze Model Sumber Overtime dari Backend &amp; konversi otomatis ke format Mock Up OT 2">
                                <i class="bi bi-cloud-download me-1"></i>Sync Backend (Sumber OT)
                            </button>
                            <button type="button" class="btn-upload-att" id="otBtnImportExcel" style="height: 30px; font-size: 12px;" onclick="triggerOvertimeExcelImport()">
                                <i class="bi bi-file-earmark-excel"></i> Import Excel
                            </button>
                            <button type="button" class="btn-generate-bak" id="otBtnAddRow" style="height: 30px; font-size: 12px;" onclick="addOvertimeRow()">
                                <i class="bi bi-plus-lg"></i> Tambah Baris
                            </button>
                            <button type="button" class="btn-preview text-danger" id="otBtnResetTable" style="height: 30px; padding: 0 10px; font-size: 11.5px; display: none;" onclick="resetOvertimeTable()">
                                <i class="bi bi-arrow-counterclockwise"></i> Reset Tabel
                            </button>
                            <button type="button" class="btn-preview text-danger" id="otBtnClearFile" style="height: 30px; padding: 0 10px; font-size: 11.5px; display: none;" onclick="clearOvertimeFile()">
                                <i class="bi bi-arrow-counterclockwise"></i> Hapus File
                            </button>
                        </div>
                    </div>

                    <!-- Mode 1: Input Tabel Dinamis (Menyesuaikan Format Project + Acuan Hitung dari Library) -->
                    <div id="otManualBox">
                        <div id="otActiveRuleBanner" class="px-3 py-2 border-bottom d-flex justify-content-between align-items-center flex-wrap gap-2" style="background:#F8FAFC; font-size:11.5px;"></div>
                        <div id="otEmptyPasteZone" class="p-4" style="display:none;">
                            <div class="drop-zone" onclick="document.getElementById('otPasteCatcher').focus()" ondragover="handleDropZoneDragOver(event, this)" ondragleave="handleDropZoneDragLeave(event, this)" ondrop="handleDropZoneDrop(event, this, importOvertimeExcel)">
                                <i class="bi bi-table text-success" style="font-size: 28px;"></i>
                                <div class="fw-bold text-dark mt-2">Belum ada format tabel Overtime — Import Excel atau Paste (Ctrl+V) di sini</div>
                                <div class="text-muted mt-1" style="font-size: 12px;">Header &amp; jumlah kolom akan otomatis menyesuaikan format file Overtime project Anda, lalu kolom acuan dari <strong>Library</strong> akan otomatis di-SUM ke <strong>Revenue</strong>.</div>
                                <div class="mt-3 mx-auto" style="max-width: 440px;">
                                    <textarea id="otPasteCatcher" rows="2" class="form-control form-control-sm text-center" style="font-size:11.5px; border:1px dashed #14B8A6; background:#F0FDFA; resize:none;" placeholder="Klik kotak ini lalu tekan Ctrl+V untuk Paste langsung dari Excel..." onpaste="handleOvertimePaste(event, 0, 0)" oninput="this.value=''"></textarea>
                                </div>
                                <div class="d-flex justify-content-center gap-2 mt-3 flex-wrap">
                                    <button type="button" class="btn-outline-soft" style="height:30px; font-size:12px; border-color:#0D9488; color:#0F766E;" onclick="event.stopPropagation(); syncOvertimeFromBackendModel()">
                                        <i class="bi bi-cloud-download me-1"></i>Sync Backend (Model Sumber OT)
                                    </button>
                                    <button type="button" class="btn-upload-att" style="height:30px; font-size:12px;" onclick="event.stopPropagation(); triggerOvertimeExcelImport()">
                                        <i class="bi bi-file-earmark-excel"></i> Pilih File Excel
                                    </button>
                                    <button type="button" class="btn-outline-soft" style="height:30px; font-size:12px;" onclick="event.stopPropagation(); initCustomOvertimeGrid()">
                                        <i class="bi bi-plus-square"></i> Buat Tabel Kosong
                                    </button>
                                </div>
                            </div>
                        </div>
                        <div class="lines-table-wrap" id="otDynamicTableWrap" style="display:none;">
                            <table class="excel-grid-table">
                                <thead id="otTableHead"></thead>
                                <tbody id="otTableBody"></tbody>
                                <tfoot id="otTableFoot"></tfoot>
                            </table>
                        </div>
                    </div>

                    <!-- Mode 2: Attach File (Untuk Project dengan Konsep OT Berbeda) -->
                    <div id="otAttachBox" class="p-4" style="display: none;">
                        <div class="row g-3 align-items-end mb-3">
                            <div class="col-md-5">
                                <label class="bak-micro-label">REKAP TOTAL NOMINAL OVERTIME (IDR) — OPSIONAL</label>
                                <input type="number" class="bak-field-input" id="otCustomRekapNominal" placeholder="Contoh: 138000" oninput="renderOvertimePreview()">
                            </div>
                        </div>
                        <div class="drop-zone" onclick="document.getElementById('otAttachInput').click()" ondragover="handleDropZoneDragOver(event, this)" ondragleave="handleDropZoneDragLeave(event, this)" ondrop="handleDropZoneDrop(event, this, handleOvertimeFileUpload)">
                            <input type="file" id="otAttachInput" accept=".xlsx,.xls,.csv,.pdf,.ppt,.pptx,.png,.jpg,.jpeg,.webp,.gif" style="display: none;" onchange="handleOvertimeFileUpload(this)">
                            <i class="bi bi-cloud-arrow-up text-success" style="font-size: 28px;"></i>
                            <div class="fw-bold text-dark mt-2">Attach File Overtime (Format Custom Klien)</div>
                            <div class="text-muted mt-1" style="font-size: 12px;">Drag &amp; drop atau klik untuk memilih file (.xlsx, .xls, .csv, .pdf, .ppt, .pptx, .png, .jpg)</div>
                        </div>
                        <div id="otUploadResult" class="mt-3" style="display: none;"></div>
                    </div>
                </div>

                <!-- Preview Data Overtime -->
                <div class="lines-card">
                    <div class="lines-card-header">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Preview Data Overtime</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="otPreviewCountBadge">2 rows</span>
                        </div>
                        <span class="badge-currency" id="otPreviewBadge">IDR</span>
                    </div>
                    <div class="lines-table-wrap" id="otPreviewWrap"></div>
                </div>
            </div>

            <!-- SUB-TAB DINAMIS: ATTACH GAMBAR & FILE (EXCEL / PDF / PPT) + PREVIEW PER HALAMAN -->
            <div id="inputSubPanelCustom" style="display: none;">
                <div class="lines-card mb-3">
                    <div class="lines-card-header">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title" id="customSubTitle">Support File</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="customSubBadge">Attach Gambar &amp; File</span>
                        </div>
                        <div class="d-flex align-items-center gap-2">
                            <button type="button" class="btn-preview text-danger" id="btnClearCustomFile" style="height: 28px; padding: 0 10px; font-size: 11.5px; display: none;" onclick="clearCustomSupportFile()" title="Hapus file yang sudah di-attach">
                                <i class="bi bi-arrow-counterclockwise"></i> Hapus File
                            </button>
                            <span class="badge-currency">Excel / PDF / PPT / Gambar</span>
                        </div>
                    </div>
                    <div class="p-4">
                        <div class="drop-zone" onclick="document.getElementById('customSupportUpload').click()" ondragover="handleDropZoneDragOver(event, this)" ondragleave="handleDropZoneDragLeave(event, this)" ondrop="handleDropZoneDrop(event, this, handleCustomSupportUpload)">
                            <input type="file" id="customSupportUpload" accept=".xlsx,.xls,.csv,.pdf,.ppt,.pptx,.png,.jpg,.jpeg,.webp,.gif" style="display: none;" onchange="handleCustomSupportUpload(this)">
                            <i class="bi bi-cloud-arrow-up text-success" style="font-size: 28px;"></i>
                            <div class="fw-bold text-dark mt-2" id="customDropTitle">Attach Gambar &amp; File (Excel / PDF / PPT)</div>
                            <div class="text-muted mt-1" style="font-size: 12px;">Drag &amp; drop atau klik untuk memilih file (.xlsx, .xls, .csv, .pdf, .ppt, .pptx, .png, .jpg)</div>
                        </div>
                        <div id="customUploadResult" class="mt-3" style="display: none;"></div>
                    </div>
                </div>

                <!-- Preview Data Support File Dinamis (Per Halaman / Slide / Sheet) -->
                <div class="lines-card">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title" id="customPreviewTitle">Preview Data Support File</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="customPreviewCountBadge">0 halaman</span>
                        </div>
                        <div class="d-flex align-items-center gap-2 flex-wrap">
                            <div id="customPreviewPager" style="display: none; align-items: center; gap: 6px;">
                                <button type="button" class="btn-preview" style="height: 28px; padding: 0 10px; font-size: 11.5px;" onclick="changeCustomPreviewPage(-1)">
                                    <i class="bi bi-chevron-left"></i> Prev
                                </button>
                                <span class="badge-mode" id="customPageIndicator">Halaman 1 / 1</span>
                                <button type="button" class="btn-preview" style="height: 28px; padding: 0 10px; font-size: 11.5px;" onclick="changeCustomPreviewPage(1)">
                                    Next <i class="bi bi-chevron-right"></i>
                                </button>
                            </div>
                            <span class="badge-currency" id="customPreviewFileBadge">No File</span>
                        </div>
                    </div>
                    <div id="customPreviewSheetTabs" class="px-3 pt-2 d-flex gap-2 flex-wrap" style="display: none !important;"></div>
                    <div class="lines-table-wrap" id="customPreviewContentWrap">
                        <table class="lines-table">
                            <thead id="customPreviewHead">
                                <tr>
                                    <th style="width: 50px;">No.</th>
                                    <th>Kolom Data</th>
                                </tr>
                            </thead>
                            <tbody id="customPreviewBody">
                                <tr>
                                    <td colspan="2" class="text-center text-muted py-4" style="font-size: 12px;">Belum ada file yang di-attach untuk di-preview.</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>

            <!-- SUB-TAB KHUSUS: NOTICE INVOICE TEMU (FORMAT MODEL INVOICE TEMU.XLSX) -->
            <div id="inputSubPanelTemu" style="display: none;">
                <div class="lines-card mb-3">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Notice Invoice Temu</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items">Temu Invoice</span>
                        </div>
                        <div class="d-flex align-items-center gap-2">
                            <span class="badge-currency">USD</span>
                        </div>
                    </div>
                    <div class="p-4">
                        <!-- Title & Subtitle -->
                        <div class="row g-3 mb-3">
                            <div class="col-md-4">
                                <label class="bak-micro-label">SETTLEMENT BILL TITLE</label>
                                <input type="text" class="bak-field-input" id="temuBillTitle" value="Settlement bill for June" oninput="renderTemuInvoice()">
                            </div>
                            <div class="col-md-8">
                                <label class="bak-micro-label">BUSINESS DESCRIPTION</label>
                                <input type="text" class="bak-field-input" id="temuBusinessDesc" value="Transcosmos Product's Price Comparison Data Annotation Business- Price Per FTE" oninput="renderTemuInvoice()">
                            </div>
                        </div>

                        <!-- 1. Business Metrics & KPI -->
                        <div class="bak-sub-title mb-2">BUSINESS METRICS &amp; KPI</div>
                        <div class="lines-table-wrap mb-4">
                            <table class="excel-grid-table">
                                <thead>
                                    <tr>
                                        <th>Position</th>
                                        <th>Month</th>
                                        <th>Business Metrics</th>
                                        <th>Performance</th>
                                        <th>KPI</th>
                                        <th>All</th>
                                    </tr>
                                </thead>
                                <tbody id="temuMetricsBody"></tbody>
                            </table>
                        </div>

                        <!-- 2. Annotator & TL Settlement Data -->
                        <div class="row g-4 mb-4">
                            <div class="col-md-6">
                                <div class="bak-sub-title mb-2">ANNOTATOR SETTLEMENT DATA</div>
                                <table class="excel-grid-table">
                                    <thead>
                                        <tr>
                                            <th style="text-align: left;">Komponen</th>
                                            <th>Nilai</th>
                                        </tr>
                                    </thead>
                                    <tbody id="temuAnnotatorBody"></tbody>
                                </table>
                            </div>
                            <div class="col-md-6">
                                <div class="bak-sub-title mb-2">TL SETTLEMENT DATA (NON-STANDARD GROUP)</div>
                                <table class="excel-grid-table">
                                    <thead>
                                        <tr>
                                            <th style="text-align: left;">Komponen</th>
                                            <th>Nilai</th>
                                        </tr>
                                    </thead>
                                    <tbody id="temuTlBody"></tbody>
                                </table>
                            </div>
                        </div>

                        <!-- 3. Deduction -->
                        <div class="bak-sub-title mb-2">DEDUCTION</div>
                        <div class="lines-table-wrap mb-4">
                            <table class="excel-grid-table">
                                <thead>
                                    <tr>
                                        <th style="text-align: left;">Deduction</th>
                                        <th>Quantity</th>
                                        <th>Amount per case</th>
                                        <th>Total</th>
                                    </tr>
                                </thead>
                                <tbody id="temuDeductionBody"></tbody>
                                <tfoot id="temuDeductionFoot"></tfoot>
                            </table>
                        </div>

                        <!-- 4. Summary & Bank Info -->
                        <div class="row g-4">
                            <div class="col-md-6">
                                <div class="bak-sub-title mb-2">SUMMARY AMOUNT (USD)</div>
                                <table class="excel-grid-table">
                                    <tbody id="temuSummaryBody"></tbody>
                                </table>
                            </div>
                            <div class="col-md-6">
                                <div class="bak-sub-title mb-2">PAYMENT &amp; BANK DETAILS</div>
                                <table class="excel-grid-table">
                                    <tbody id="temuBankBody"></tbody>
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Preview Data Notice Invoice Temu -->
                <div class="lines-card">
                    <div class="lines-card-header">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Preview Data Notice Invoice Temu</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items" id="temuPreviewTitleBadge">Settlement bill for June</span>
                        </div>
                        <span class="badge-currency">USD</span>
                    </div>
                    <div class="p-4" id="temuPreviewBox"></div>
                </div>
            </div>

            <!-- SUB-TAB KHUSUS: GOOGLE FINANCE EXCHANGE RATE (MODEL GOOGLE FINANCE.XLSX) -->
            <div id="inputSubPanelGoogleFinance" style="display: none;">
                <div class="lines-card mb-3">
                    <div class="lines-card-header flex-wrap gap-2">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Google Finance Exchange Rate</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items">Exchanges Google Rate 2026</span>
                        </div>
                        <div class="d-flex align-items-center gap-2">
                            <input type="file" id="gfExcelInput" accept=".xlsx,.xls,.csv" style="display: none;" onchange="importGfExcel(this)">
                            <button type="button" class="btn-upload-att" style="height: 32px; font-size: 12px;" onclick="document.getElementById('gfExcelInput').click()">
                                <i class="bi bi-file-earmark-excel"></i> Import Excel
                            </button>
                            <span class="badge-currency">1 USD &rarr; IDR</span>
                        </div>
                    </div>
                    <div class="lines-table-wrap">
                        <table class="excel-grid-table" id="gfGridTable">
                            <thead id="gfGridHead"></thead>
                            <tbody id="gfGridBody"></tbody>
                        </table>
                    </div>
                </div>

                <!-- Preview Data Google Finance Exchange Rate -->
                <div class="lines-card">
                    <div class="lines-card-header">
                        <div class="lines-title-group">
                            <span class="dot-green"></span>
                            <span class="lines-title">Preview Data Google Finance Exchange Rate</span>
                            <span class="lines-divider">|</span>
                            <span class="badge-items">Monthly Average (1 USD to IDR)</span>
                        </div>
                        <span class="badge-currency">IDR</span>
                    </div>
                    <div class="lines-table-wrap">
                        <table class="lines-table">
                            <thead id="gfPreviewHead"></thead>
                            <tbody id="gfPreviewBody"></tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>

        <!-- =========================================================
             TAB 4: LIBRARY BAK (SIDEBAR CORRESPONDENT DATA + SUPPORT FILE)
        ========================================================= -->
        <div id="tabPanelLibrary" style="display: none;">
            <div class="lib-layout">
                <!-- Left Sidebar Menu (sesuai gambar) -->
                <aside class="lib-sidebar">
                    <div class="lib-sidebar-group">List Master</div>
                    <button type="button" class="lib-side-btn active" id="libSideBtnCorespondent" onclick="switchLibSubMenu('corespondent')">
                        <i class="bi bi-person-vcard"></i>
                        <span>Correspondence Data Master</span>
                    </button>
                    <button type="button" class="lib-side-btn" id="libSideBtnServiceType" onclick="switchLibSubMenu('serviceType')">
                        <i class="bi bi-layers"></i>
                        <span>Type of Service (BAK)</span>
                    </button>
                    <button type="button" class="lib-side-btn" id="libSideBtnSupport" onclick="switchLibSubMenu('support')">
                        <i class="bi bi-paperclip"></i>
                        <span>Additional Support File Master</span>
                    </button>
                    <button type="button" class="lib-side-btn" id="libSideBtnLogic" onclick="switchLibSubMenu('logic')">
                        <i class="bi bi-cpu"></i>
                        <span>Logic Additional Support File Master</span>
                    </button>
                </aside>

                <!-- Right Content -->
                <div class="lib-content">
                    <!-- Sub-Menu 1: Coresspondent Data Master -->
                    <div id="libSubPanelCorespondent">
                        <div class="bak-card">
                            <div class="generated-row mt-0">
                                <span>Generated:</span>
                                <button type="button" class="generated-pill" onclick="openHistoryModal()">
                                    <span id="libGeneratedLatestLabel">Sep 2026 (7)</span>
                                </button>
                            </div>

                            <!-- Action Bar: Nama Project (kotak merah) + View/Edit Toggle -->
                            <div class="bak-action-bar">
                                <div class="d-flex align-items-center gap-3 flex-wrap" style="min-width: 340px; flex: 1; max-width: 560px;">
                                    <span class="bak-field-label fw-semibold text-dark text-nowrap" style="min-width: 95px;">Nama Project</span>
                                    <div class="bak-lib-field-container flex-grow-1" data-lib-field="projectName"></div>
                                </div>

                                <div class="d-flex align-items-center gap-2">
                                    <button type="button" class="btn-generate-bak" id="btnSaveLibEntry" style="display: none; height: 32px; font-size: 12px;" onclick="saveLibFormToList()">
                                        <i class="bi bi-check-lg"></i> Simpan ke List
                                    </button>
                                    <div class="mode-segmented">
                                        <button type="button" class="mode-seg-btn active" id="libBtnViewMode" onclick="setLibFormMode('view')">
                                            <i class="bi bi-eye"></i> View
                                        </button>
                                        <button type="button" class="mode-seg-btn" id="libBtnEditMode" onclick="setLibFormMode('edit')">
                                            <i class="bi bi-pencil"></i> Edit
                                        </button>
                                    </div>
                                </div>
                            </div>

                            <!-- Customer & PO Info -->
                            <div class="bak-form-grid">
                                <div class="d-flex flex-column gap-2">
                                    <div class="bak-field-row">
                                        <span class="bak-field-label">Customer Legal Name *</span>
                                        <div class="bak-lib-field-container" data-lib-field="customerLegalName"></div>
                                    </div>
                                    <div class="bak-field-row">
                                        <span class="bak-field-label">Customer Address</span>
                                        <div class="bak-lib-field-container" data-lib-field="customerAddress"></div>
                                    </div>
                                    <div class="bak-field-row">
                                        <span class="bak-field-label">Work Description</span>
                                        <div class="bak-lib-field-container" data-lib-field="workDescription"></div>
                                    </div>
                                </div>
                                <div class="d-flex flex-column gap-2">
                                    <div class="bak-field-row">
                                        <span class="bak-field-label">PO Number</span>
                                        <div class="bak-lib-field-container" data-lib-field="poNumber"></div>
                                    </div>
                                    <div class="bak-field-row">
                                        <span class="bak-field-label">PPN %</span>
                                        <div class="bak-lib-field-container" data-lib-field="ppnPercent"></div>
                                    </div>
                                </div>
                            </div>

                            <hr class="bak-section-divider">

                            <!-- Customer Acceptance & Submitted By -->
                            <div class="bak-form-grid">
                                <div>
                                    <div class="bak-sub-title">CUSTOMER ACCEPTANCE</div>
                                    <div class="d-flex flex-column gap-2">
                                        <div class="bak-field-row">
                                            <span class="bak-field-label">Print Name</span>
                                            <div class="bak-lib-field-container" data-lib-field="custPrintName"></div>
                                        </div>
                                        <div class="bak-field-row">
                                            <span class="bak-field-label">Title</span>
                                            <div class="bak-lib-field-container" data-lib-field="custTitle"></div>
                                        </div>
                                    </div>
                                </div>
                                <div>
                                    <div class="bak-sub-title">SUBMITTED BY (PT. TRANSCOSMOS INDONESIA)</div>
                                    <div class="d-flex flex-column gap-2">
                                        <div class="bak-field-row">
                                            <span class="bak-field-label">Print Name</span>
                                            <div class="bak-lib-field-container" data-lib-field="subPrintName"></div>
                                        </div>
                                        <div class="bak-field-row">
                                            <span class="bak-field-label">Title</span>
                                            <div class="bak-lib-field-container" data-lib-field="subTitle"></div>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <!-- List Data yang diinput -->
                        <div class="lines-card">
                            <div class="lines-card-header">
                                <div class="lines-title-group">
                                    <span class="dot-green"></span>
                                    <span class="lines-title">List Data Library BAK</span>
                                    <span class="lines-divider">|</span>
                                    <span class="badge-items" id="libListCountBadge">3 items</span>
                                </div>
                                <span class="badge-currency">Saved Master Data</span>
                            </div>
                            <div class="lines-table-wrap">
                                <table class="lines-table">
                                    <thead>
                                        <tr>
                                            <th>No.</th>
                                            <th>Nama Project</th>
                                            <th>Customer Legal Name</th>
                                            <th>Customer Address</th>
                                            <th>Work Description</th>
                                            <th>PO Number</th>
                                            <th class="th-num">PPN %</th>
                                            <th>Customer Acceptance</th>
                                            <th>Submitted By</th>
                                            <th>Aksi</th>
                                        </tr>
                                    </thead>
                                    <tbody id="libraryTableBody"></tbody>
                                </table>
                            </div>
                        </div>
                    </div>

                    <!-- Sub-Menu 1B: Type of Service (BAK) Master -->
                    <div id="libSubPanelServiceType" style="display: none;">
                        <div class="bak-card">
                            <div class="d-flex justify-content-between align-items-center flex-wrap gap-3">
                                <div>
                                    <span class="bak-micro-label">MASTER DAFTAR NAMA FILE BAK · PER PROJECT</span>
                                    <h5 class="fw-bold mb-1 text-dark">Type of Service (BAK)</h5>
                                    <p class="text-muted mb-0" style="font-size: 12px;">Input daftar nama <strong>Type of Service / File BAK</strong> per Project. Nama ini otomatis menjadi pilihan di <strong>Additional Support File Master</strong>, <strong>Input Data</strong>, <strong>Revenue</strong>, dan menjadi <strong>Nama File BAK</strong> saat di-generate.</p>
                                </div>
                                <div class="d-flex align-items-end gap-2 flex-wrap">
                                    <div>
                                        <label class="bak-micro-label">FILTER / TAMBAH KE PROJECT</label>
                                        <select class="ctrl-select" id="svcMasterProjectSelect" onchange="renderServiceTypeMasterTable()" style="min-width: 250px;">
                                            <option value="__ALL__" selected>Semua Project</option>
                                            <option value="031102">[031102] Panasonic — Inhealth Tower</option>
                                            <option value="039301">[039301] Tiket.com — Customer Care</option>
                                            <option value="033106">[033106] Daikin Aircon Indonesia</option>
                                            <option value="022988">[022988] Akulaku AFI (Labour Supply)</option>
                                        </select>
                                    </div>
                                    <button type="button" class="btn-generate-bak" style="height: 34px; font-size: 12px;" onclick="addServiceFromMaster()">
                                        <i class="bi bi-plus-lg"></i> Tambah Type of Service
                                    </button>
                                </div>
                            </div>
                        </div>

                        <div class="lines-card">
                            <div class="lines-card-header">
                                <div class="lines-title-group">
                                    <span class="dot-green"></span>
                                    <span class="lines-title">Daftar Type of Service (Nama File BAK)</span>
                                    <span class="lines-divider">|</span>
                                    <span class="badge-items" id="svcMasterCountBadge">0 file BAK</span>
                                </div>
                                <span class="badge-currency">MASTER NAMA FILE BAK</span>
                            </div>
                            <div class="lines-table-wrap">
                                <table class="excel-grid-table">
                                    <thead>
                                        <tr>
                                            <th style="width: 50px;">No</th>
                                            <th style="width: 240px; text-align: left;">Project</th>
                                            <th style="text-align: left;">Nama Type of Service (Menjadi Nama File BAK)</th>
                                            <th style="width: 170px;">Support File Aktif</th>
                                            <th style="width: 170px;">Aksi</th>
                                        </tr>
                                    </thead>
                                    <tbody id="svcMasterTableBody"></tbody>
                                </table>
                            </div>
                        </div>
                    </div>

                    <!-- Sub-Menu 2: Additional Support File Master -->
                    <div id="libSubPanelSupport" style="display: none;">
                        <div class="bak-card">
                            <div class="d-flex justify-content-between align-items-center flex-wrap gap-3">
                                <div>
                                    <span class="bak-micro-label">MODEL ADDITIONAL FILE · HULU MASTER CHECKLIST</span>
                                    <h5 class="fw-bold mb-1 text-dark">Additional Support File Master (Per Type of Service / File BAK)</h5>
                                    <p class="text-muted mb-0" style="font-size: 12px;">Tentukan berapa <strong>File BAK (Type of Service)</strong> dalam 1 Project dan centang Support File-nya (fleksibel, 1 Support File bisa dipakai di beberapa BAK). Setting ini otomatis mengatur tab <strong>Input Data</strong> &amp; hasil <strong>Revenue</strong>.</p>
                                </div>
                                <div class="d-flex align-items-end gap-2 flex-wrap">
                                    <div>
                                        <label class="bak-micro-label">PILIH PROJECT</label>
                                        <select class="ctrl-select" id="supProjectSelect" onchange="onSupportProjectChange()" style="min-width: 240px;">
                                            <option value="031102" selected>[031102] Panasonic — Inhealth Tower</option>
                                            <option value="039301">[039301] Tiket.com — Customer Care</option>
                                            <option value="033106">[033106] Daikin Aircon Indonesia</option>
                                            <option value="022988">[022988] Akulaku AFI (Labour Supply)</option>
                                        </select>
                                    </div>
                                    <div>
                                        <label class="bak-micro-label">TYPE OF SERVICE / FILE BAK</label>
                                        <select class="ctrl-select" id="supServiceSelect" onchange="onSupportServiceChange(this.value)" style="min-width: 220px;"></select>
                                    </div>
                                    <button type="button" class="btn-generate-bak" style="height: 34px; font-size: 12px;" onclick="addSupportBakService()">
                                        <i class="bi bi-plus-lg"></i> Tambah File BAK
                                    </button>
                                </div>
                            </div>
                            <div class="mt-3 pt-2 border-top d-flex align-items-center justify-content-between flex-wrap gap-2">
                                <div class="d-flex align-items-center gap-2 flex-wrap" id="supServicePills"></div>
                                <div class="d-flex align-items-center gap-2">
                                    <input type="text" id="supServiceNameInput" class="bak-field-input" style="height: 30px; font-size: 12px; min-width: 220px;" placeholder="Nama Type of Service..." oninput="renameActiveSupportService(this.value)">
                                    <button type="button" class="btn btn-sm btn-outline-danger" id="supBtnDeleteService" style="height: 30px; font-size: 11px;" onclick="deleteActiveSupportService()">
                                        <i class="bi bi-trash me-1"></i>Hapus BAK
                                    </button>
                                </div>
                            </div>
                        </div>

                        <div class="lines-card">
                            <div class="lines-card-header">
                                <div class="lines-title-group">
                                    <span class="dot-green"></span>
                                    <span class="lines-title">Daftar Support File (Model Additional File)</span>
                                    <span class="lines-divider">|</span>
                                    <span class="badge-items" id="supSelectedCountBadge">3 aktif</span>
                                </div>
                                <span class="badge-currency" id="supActiveProjectBadge">[031102] Panasonic</span>
                            </div>
                            <div class="lines-table-wrap">
                                <table class="lines-table">
                                    <thead>
                                        <tr>
                                            <th style="width: 60px;">No.</th>
                                            <th>Support File</th>
                                            <th>Status di Tab Input Data</th>
                                            <th class="text-center" style="width: 140px;">Tampilkan (Checklist)</th>
                                        </tr>
                                    </thead>
                                    <tbody id="supportMasterBody"></tbody>
                                </table>
                            </div>
                        </div>
                    </div>

                    <!-- Sub-Menu 3: Logic Additional Support File Master -->
                    <div id="libSubPanelLogic" style="display: none;">
                        <div class="bak-card">
                            <div class="d-flex justify-content-between align-items-center flex-wrap gap-3">
                                <div>
                                    <span class="bak-micro-label">QUOTATION &amp; RULE ENGINE · BACKEND CORRELATION</span>
                                    <h5 class="fw-bold mb-1 text-dark">Logic Additional Support File Master</h5>
                                    <p class="text-muted mb-0" style="font-size: 12px;">Upload gambar/PDF Quotation per Project untuk menyusun <strong>Uraian Logic</strong> lengkap. Klik <strong>YES</strong> pada Validasi untuk menjalankan logic langsung ke Backend &amp; tab <strong>Input Data</strong>.</p>
                                </div>
                                <span class="badge-items" id="logicActiveCountBadge">1 aktif di Backend</span>
                            </div>
                            <div class="d-flex align-items-center gap-2 flex-wrap mt-3 pt-2 border-top">
                                <span class="bak-micro-label mb-0 me-1">SUPPORT FILE LOGIC &gt;</span>
                                <button type="button" class="nav-pill-btn active" id="logicTabBtnWaba" onclick="switchLogicFileTab('waba')">
                                    <i class="bi bi-whatsapp me-1"></i>Traffic WABA
                                </button>
                                <button type="button" class="nav-pill-btn" id="logicTabBtnOvertime" onclick="switchLogicFileTab('overtime')">
                                    <i class="bi bi-clock-history me-1"></i>Overtime
                                </button>
                                <button type="button" class="nav-pill-btn" id="logicTabBtnTelco" onclick="switchLogicFileTab('telco')">
                                    <i class="bi bi-telephone me-1"></i>Telco
                                </button>
                            </div>
                        </div>

                        <div id="logicTabPanelWaba">
                        <div class="lines-card">
                            <div class="lines-card-header">
                                <div class="lines-title-group">
                                    <span class="dot-green"></span>
                                    <span class="lines-title">Master Logic Quotation per Project</span>
                                    <span class="lines-divider">|</span>
                                    <span class="badge-items" id="logicRowCountBadge">4 projects</span>
                                </div>
                                <span class="badge-currency">IF YES RUN TO BACKEND</span>
                            </div>
                            <div class="lines-table-wrap">
                                <table class="excel-grid-table" style="min-width: 1050px;">
                                    <thead>
                                        <tr>
                                            <th rowspan="2" style="width: 210px; vertical-align: middle;">Project</th>
                                            <th style="width: 185px; background: #14532D; color: #FFFFFF; text-align: center; font-size: 11px;">Tombol</th>
                                            <th style="background: #F1F5F9; color: #334155; text-align: center; font-size: 11px;">Uraian</th>
                                            <th style="width: 155px; background: #14532D; color: #FFFFFF; text-align: center; font-size: 11px;">Tombol</th>
                                            <th style="width: 220px; background: #FEF08A; color: #713F12; text-align: center; font-size: 11px;">Process</th>
                                            <th rowspan="2" style="width: 96px; vertical-align: middle; text-align: center;">Aksi</th>
                                        </tr>
                                        <tr>
                                            <th style="background: #166534; color: #FFFFFF; text-align: center;">Upload</th>
                                            <th style="background: #F8FAFC; color: #0F172A; text-align: left;">"Uraian Logic" (Detail Spesifikasi Backend)</th>
                                            <th style="background: #166534; color: #FFFFFF; text-align: center;">Validasi YES/NO</th>
                                            <th style="background: #FDE047; color: #713F12; text-align: center;">IF YES RUN TO BACKEND</th>
                                        </tr>
                                    </thead>
                                    <tbody id="logicMasterBody"></tbody>
                                </table>
                            </div>
                        </div>
                        </div>

                        <div id="logicTabPanelOvertime" style="display: none;">
                            <div class="lines-card mb-3">
                                <div class="lines-card-header">
                                    <div class="lines-title-group">
                                        <span class="dot-green"></span>
                                        <span class="lines-title">Format Header Standar Overtime (Frozen Logic)</span>
                                        <span class="lines-divider">|</span>
                                        <span class="badge-items">Berlaku untuk Semua Project</span>
                                    </div>
                                    <span class="badge-currency">SUM [Total Overtime] &rarr; REVENUE</span>
                                </div>
                                <div class="p-3 border-bottom" style="background: #F0FDF4; font-size: 12px; color: #14532D;">
                                    <i class="bi bi-lock-fill me-1"></i>
                                    <strong>Logic Ter-Freeze (Standar):</strong> Data sumber SPL Backend diolah dengan basis <code>Fix Income / 173</code> (<em>1st Hour Workday 1.5&times;, 2nd Hour Onward &amp; Day Off 2&times;</em>), lalu <strong>SUM kolom <code>Total Overtime</code></strong> otomatis di-reflect ke tab <strong>Revenue</strong>.
                                </div>
                                <div class="p-3">
                                    <div class="bak-micro-label mb-2">1. CONTOH FORMAT HEADER &mdash; TABEL PERTAMA (UNIQUE OVERVIEW)</div>
                                    <div class="lines-table-wrap mb-3">
                                        <table class="lines-table">
                                            <thead>
                                                <tr>
                                                    <th style="width:46px;">No</th>
                                                    <th>NIK</th>
                                                    <th>Name</th>
                                                    <th>Title</th>
                                                    <th>Date</th>
                                                    <th style="background:#ECFDF5; color:#0F766E;">Fix Income (Edit Manual)</th>
                                                </tr>
                                            </thead>
                                            <tbody>
                                                <tr>
                                                    <td class="text-muted">1</td>
                                                    <td class="font-monospace">2261287</td>
                                                    <td class="fw-semibold text-dark">Julian Aldi Pramono</td>
                                                    <td class="text-muted">Staff HR HO</td>
                                                    <td>16-Sep-2026 &ndash; 15-Oct-2026</td>
                                                    <td class="td-actual fw-bold">Rp 5.730.000</td>
                                                </tr>
                                            </tbody>
                                        </table>
                                    </div>

                                    <div class="bak-micro-label mb-2">2. CONTOH FORMAT HEADER &mdash; TABEL KEDUA (PREVIEW DATA OVERTIME / MOCK UP OT 2)</div>
                                    <div class="lines-table-wrap">
                                        <table class="lines-table">
                                            <thead>
                                                <tr>
                                                    <th>NO</th>
                                                    <th>NIK</th>
                                                    <th>Name</th>
                                                    <th>Title</th>
                                                    <th>Date (DD/MM/YYYY)</th>
                                                    <th>Fix Income</th>
                                                    <th>Code Shift</th>
                                                    <th class="th-num">Total Jam Lembur</th>
                                                    <th class="th-num">1st Hour</th>
                                                    <th class="th-num">1st Hour Amount</th>
                                                    <th class="th-num">2nd hour onward</th>
                                                    <th class="th-num">2nd Hour Amount</th>
                                                    <th class="th-num" style="background:#ECFDF5; color:#0F766E;">Total Overtime <span class="badge bg-success-subtle text-success" style="font-size:9px;">SUM</span></th>
                                                    <th>Remarks</th>
                                                </tr>
                                            </thead>
                                            <tbody>
                                                <tr>
                                                    <td class="text-muted">1</td>
                                                    <td class="font-monospace">2261287</td>
                                                    <td class="fw-semibold text-dark">Julian Aldi Pramono</td>
                                                    <td class="text-muted">Staff HR HO</td>
                                                    <td>16-Sep-2026</td>
                                                    <td>5.730.000</td>
                                                    <td>P15</td>
                                                    <td class="td-num">03:00</td>
                                                    <td class="td-num">01:00</td>
                                                    <td class="td-num">49,682.08</td>
                                                    <td class="td-num">02:00</td>
                                                    <td class="td-num">132,485.55</td>
                                                    <td class="td-actual fw-bold">Rp 182.168</td>
                                                    <td class="text-muted">&mdash;</td>
                                                </tr>
                                            </tbody>
                                        </table>
                                    </div>
                                </div>
                            </div>
                        </div>

                        <div id="logicTabPanelTelco" style="display: none;">
                            <div class="lines-card">
                                <div class="lines-card-header">
                                    <div class="lines-title-group">
                                        <span class="dot-green"></span>
                                        <span class="lines-title">Master Logic Telco per Project</span>
                                    </div>
                                    <span class="badge-items">Coming Soon</span>
                                </div>
                                <div class="p-4 text-center text-muted" style="font-size: 12.5px;">
                                    <i class="bi bi-telephone fs-4 d-block mb-2 text-secondary"></i>
                                    Area khusus pengaturan logic <strong>Telco</strong> per Project (mis. tarif per durasi/CDR &amp; validasi Backend) akan ditempatkan di tab ini.
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>

    </div>

    <!-- =========================================================
         MODALS (PROJECT SELECTOR, HISTORY, PREVIEW, UPLOAD)
    ========================================================= -->
    <!-- Logic Quotation Image Zoom Modal -->
    <div class="modal fade" id="logicImageZoomModal" tabindex="-1">
        <div class="modal-dialog modal-xl modal-dialog-centered">
            <div class="modal-content border-0 shadow-lg" style="border-radius: 14px; overflow: hidden;">
                <div class="modal-header border-bottom">
                    <h6 class="modal-title fw-bold" id="logicZoomTitle">Preview Gambar Quotation</h6>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body text-center bg-light p-3" style="max-height: 82vh; overflow: auto;">
                    <img id="logicZoomImg" src="" alt="Preview Quotation" style="max-width: 100%; height: auto; border-radius: 8px; border: 1px solid #CBD5E1;">
                </div>
            </div>
        </div>
    </div>

    <!-- Overtime Library Required Message Box -->
    <div class="modal fade" id="otLibraryRequiredModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content border-0 shadow-lg" style="border-radius: 14px; overflow: hidden;">
                <div class="modal-header border-bottom" style="background: #FEF2F2;">
                    <h6 class="modal-title fw-bold text-danger d-flex align-items-center gap-2">
                        <i class="bi bi-exclamation-triangle-fill"></i>
                        <span>Logic Overtime di Library / Backend Belum Diisi</span>
                    </h6>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body p-4" style="font-size: 13px; color: #334155;">
                    <p class="mb-2">Project <strong id="otReqModalProjectName">[031102] Panasonic</strong> belum memiliki aturan <strong>Kolom Nominal Acuan</strong> yang aktif (<strong>RUN TO BACKEND / YES</strong>) di <strong>Library BAK</strong>.</p>
                    <p class="mb-0 text-muted" style="font-size: 12px;">Silakan isi dulu nama kolom acuan SUM di <strong>Library BAK &rarr; Logic Additional Support File Master &rarr; Overtime</strong> lalu klik <strong>YES</strong> sebelum melakukan Paste atau Import data.</p>
                </div>
                <div class="modal-footer border-top bg-light">
                    <button type="button" class="btn btn-sm btn-outline-secondary" data-bs-dismiss="modal">Tutup</button>
                    <button type="button" class="btn btn-sm btn-success fw-semibold" onclick="goToOvertimeLibraryMaster()">
                        <i class="bi bi-box-arrow-up-right me-1"></i>Buka Library Overtime
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- Project Selector Modal -->
    <div class="modal fade" id="projectModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content border-0 shadow-lg" style="border-radius: 14px;">
                <div class="modal-header border-bottom">
                    <h6 class="modal-title fw-bold">Pilih Job Code / Project</h6>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body p-3">
                    <div class="list-group list-group-flush" id="projectListGroup"></div>
                </div>
            </div>
        </div>
    </div>

    <!-- History Modal -->
    <div class="modal fade" id="historyModal" tabindex="-1">
        <div class="modal-dialog modal-lg modal-dialog-centered">
            <div class="modal-content border-0 shadow-lg" style="border-radius: 14px;">
                <div class="modal-header border-bottom">
                    <h6 class="modal-title fw-bold"><i class="bi bi-clock-history text-primary me-2"></i>Riwayat Generate BAK — <span id="histModalProj"></span></h6>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body p-0">
                    <table class="lines-table mb-0">
                        <thead>
                            <tr>
                                <th>Versi</th>
                                <th>Periode</th>
                                <th>No. BAK</th>
                                <th class="th-num">Total Actual</th>
                                <th>Generated At</th>
                                <th>Aksi</th>
                            </tr>
                        </thead>
                        <tbody id="historyModalBody"></tbody>
                    </table>
                </div>
            </div>
        </div>
    </div>

    <!-- Preview BAK Modal -->
    <div class="modal fade" id="previewModal" tabindex="-1">
        <div class="modal-dialog modal-xl modal-dialog-centered modal-dialog-scrollable">
            <div class="modal-content border-0 shadow-lg" style="border-radius: 14px;">
                <div class="modal-header border-bottom">
                    <h6 class="modal-title fw-bold"><i class="bi bi-file-earmark-text text-success me-2"></i>Preview Dokumen Berita Acara Kerja (BAK)</h6>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body p-4" id="previewModalBody" style="background: #F8FAFC;"></div>
                <div class="modal-footer border-top">
                    <button type="button" class="btn-preview" data-bs-dismiss="modal">Tutup</button>
                    <button type="button" class="btn-generate-bak" onclick="window.print()"><i class="bi bi-printer"></i> Print / Save PDF</button>
                </div>
            </div>
        </div>
    </div>

    <!-- Upload Attendance Modal -->
    <div class="modal fade" id="uploadModal" tabindex="-1">
        <div class="modal-dialog modal-dialog-centered">
            <div class="modal-content border-0 shadow-lg" style="border-radius: 14px;">
                <div class="modal-header border-bottom">
                    <h6 class="modal-title fw-bold"><i class="bi bi-cloud-arrow-up text-success me-2"></i>Upload Konfirmasi Attendance</h6>
                    <button type="button" class="btn-close" data-bs-dismiss="modal"></button>
                </div>
                <div class="modal-body p-4">
                    <div class="drop-zone" onclick="document.getElementById('modalAttFile').click()" ondragover="handleDropZoneDragOver(event, this)" ondragleave="handleDropZoneDragLeave(event, this)" ondrop="handleDropZoneDrop(event, this, handleModalAttendance)">
                        <input type="file" id="modalAttFile" accept=".xlsx,.xls,.csv" style="display: none;" onchange="handleModalAttendance(this)">
                        <i class="bi bi-file-earmark-excel text-success" style="font-size: 32px;"></i>
                        <div class="fw-bold mt-2">Pilih File Excel / CSV Konfirmasi Attendance</div>
                        <div class="text-muted mt-1" style="font-size: 12px;">Opsional: digunakan untuk memperbarui Qty Aktual pada tabel Lines.</div>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- Toast -->
    <div class="tf-toast" id="tfToast">
        <i class="bi bi-check-circle-fill text-success"></i>
        <span id="tfToastMsg">Berhasil disimpan</span>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        /* =========================================================
           STATE & MOCK DATA
        ========================================================= */
        const PROJECTS = [
            { code: '031102', name: 'Panasonic', currency: 'IDR', generatedLabel: 'Sep 2026 (7)', historyCount: 7 },
            { code: '039301', name: 'Tiket.com — Customer Care', currency: 'IDR', generatedLabel: 'Nov 2026 (4)', historyCount: 4 },
            { code: '033106', name: 'Daikin Aircon Indonesia', currency: 'IDR', generatedLabel: 'Oct 2026 (3)', historyCount: 3 },
            { code: '022988', name: 'Akulaku AFI (Labour Supply)', currency: 'IDR', generatedLabel: 'Dec 2026 (2)', historyCount: 2 },
            { code: '031104', name: 'Asus', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031105', name: 'Philips Call Center', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031201', name: 'Danone Aqua Menyapa', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031112', name: 'Danone Telepharma', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031202', name: 'Danone ELN', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031109', name: 'BTN Inbound', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031205', name: 'DKT Intl Inbound', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031111', name: 'Midea Outbond Survey Serv', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031113', name: 'Hana Bank Contact Center', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032101', name: 'Pristine8+', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032102', name: 'CBN', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032104', name: 'Omron', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032301', name: 'Indofood', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032401', name: 'Nestle Contact Center', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032109', name: 'Trakindo', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032103', name: 'Unicharm', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031103', name: 'Hitachi - Inbound Service', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031106', name: 'Hitachi - HCMI', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '031107', name: 'Hitachi - TMMI', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033105', name: 'Contact Center P&C Sampoerna', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033108', name: 'HM Sampoerna – P&C Adm Project', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '061101', name: 'Ajinomoto', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '035101', name: 'Halo BCA QA2', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '035104', name: 'BCA Inbound Service', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032402', name: 'OCBC', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '032303', name: 'BAF', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033101', name: 'Unilever Suara Konsumen', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033104', name: 'KTB Mitsubishi Fuso', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033107', name: 'Reckitt', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033202', name: 'Hennge', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033203', name: 'Lotte Mart', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033301', name: 'ICI Paints', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033302', name: 'Dipo Star Finance', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033305', name: 'Midtrans Contact Center', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033307', name: 'Dipo Star Contact Center', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033312', name: 'Miniso – Offshore Marketplace', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033102', name: 'MMKSI Telesurvey', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033103', name: 'MMKSI - Inbound Call', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '033309', name: 'Trifita Inbound CC', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034202', name: 'Tiktok GEC MOD', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034301', name: 'Tiktok GEC PQL', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034401', name: 'Tiktok GEC KG', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034402', name: 'Tiktok GEC SEA', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034602', name: 'Tiktok GEC SPG', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034701', name: 'TikTok GEC- Seller Appeal /BNPL', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034801', name: 'TikTok GEC- SPS', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '035401', name: 'Temu', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036108', name: 'BTN Contact Center', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036117', name: 'Omron Labour Supply', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036119', name: 'OCBC IT Service desk', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036107', name: 'Chat Services Parama', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036109', name: 'Akulaku Tier 1&2', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036110', name: 'Akulaku In-Out bound', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036118', name: 'FitAja', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036102', name: 'Traveloka Accom Acct Asst', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036103', name: 'Traveloka Accom Prebuy', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036105', name: 'Traveloka Korean Interpreter', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036113', name: 'Lazada Manpower', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '036120', name: 'Tiket.com Labour Supply', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '039101', name: 'Lazada', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '039102', name: 'Lazada BizRisk', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '039201', name: 'Trip.com', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '081102', name: 'Trip.com CS', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '039202', name: 'MAP Active', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '039204', name: 'Anker CCS', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '081101', name: 'Binus', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034501', name: '#N/A', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 },
            { code: '034104', name: '#N/A', currency: 'IDR', generatedLabel: 'Dec 2026 (0)', historyCount: 0 }
        ];

        let state = {
            activeTab: 'revenue',
            formMode: 'view',
            projectIndex: 0,
            year: '2026',
            month: 'Dec',
            meta: {
                customerLegalName: '',
                customerAddress: '',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '',
                custTitle: '',
                subPrintName: '',
                subTitle: ''
            },
            lines: [
                { category: 'Manpower', item: 'Admin (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'Agent (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'Agent Bahasa - JKT (Production)', unitPrice: 15071175, forecastAmount: 143535000, qty: 10, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'MIS (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'OM (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'QA (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'RTFM (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'SPV (Production)', unitPrice: 14353500, forecastAmount: 14353500, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'Support (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'Team Leader - JKT (Production)', unitPrice: 14353500, forecastAmount: 14353500, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'Trainer (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Manpower', item: 'WFM (Production)', unitPrice: 0, forecastAmount: 0, qty: 0, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Business Initiate Traffic Monthly (Monthly)', unitPrice: 800, forecastAmount: 1200000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Data Package for Number 08111 660 770 (Monthly)', unitPrice: 150000, forecastAmount: 150000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Data Package for Number 08111 947 111 (Monthly)', unitPrice: 150000, forecastAmount: 150000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Data Package for Number 082 11130 4455 (Monthly)', unitPrice: 150000, forecastAmount: 150000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Dedicated WA Business Initiative Server (Monthly)', unitPrice: 1750000, forecastAmount: 1750000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Monthly Telco (Split Charging 0804 & Outbound Call) (Monthly)', unitPrice: 5000000, forecastAmount: 5000000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Mystery Shopping - Masking Number (Monthly)', unitPrice: 50000, forecastAmount: 50000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Rental and Maintenance Fee IVR to WA Server (Monthly)', unitPrice: 3000000, forecastAmount: 3000000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'Subscription Cost (Monthly)', unitPrice: 2500000, forecastAmount: 2500000, qty: 1, unit: 'UNIT', reason: '', notes: '' },
                { category: 'Telco - Subscription', item: 'TransCXP (Monthly)', unitPrice: 1200000, forecastAmount: 16800000, qty: 1, unit: 'UNIT', reason: '', notes: '' }
            ],
            library: [
                { bakNo: 'BAK/TCI/031102/2026/09-007', code: '031102', project: 'Panasonic — Inhealth Tower', period: 'Sep 2026', year: '2026', amount: 382450000, ppn: '11%', by: 'Ivan Rajendriya Ahmad', date: '30 Sep 2026', status: 'Approved' },
                { bakNo: 'BAK/TCI/031102/2026/08-006', code: '031102', project: 'Panasonic — Inhealth Tower', period: 'Aug 2026', year: '2026', amount: 375100000, ppn: '11%', by: 'Ivan Rajendriya Ahmad', date: '31 Aug 2026', status: 'Approved' },
                { bakNo: 'BAK/TCI/039301/2026/11-004', code: '039301', project: 'Tiket.com — Customer Care', period: 'Nov 2026', year: '2026', amount: 512800000, ppn: '11%', by: 'Ivan Rajendriya Ahmad', date: '01 Dec 2026', status: 'Generated' },
                { bakNo: 'BAK/TCI/033106/2026/10-003', code: '033106', project: 'Daikin Aircon Indonesia', period: 'Oct 2026', year: '2026', amount: 248900000, ppn: '11%', by: 'Ivan Rajendriya Ahmad', date: '02 Nov 2026', status: 'Pending Review' },
                { bakNo: 'BAK/TCI/022988/2025/12-012', code: '022988', project: 'Akulaku AFI (Labour Supply)', period: 'Dec 2025', year: '2025', amount: 619400000, ppn: '11%', by: 'Ivan Rajendriya Ahmad', date: '31 Dec 2025', status: 'Approved' }
            ]
        };

        /* =========================================================
           HELPERS
        ========================================================= */
        function fmtIdr(num) {
            if (!num || num === 0) return '0';
            return Math.round(num).toLocaleString('id-ID');
        }

        function showToast(msg) {
            const el = document.getElementById('tfToast');
            document.getElementById('tfToastMsg').textContent = msg;
            el.style.display = 'flex';
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => { el.style.display = 'none'; }, 3200);
        }

        /* =========================================================
           TAB SWITCHING (GREEN BOX TABS)
        ========================================================= */
        function switchBakTab(tab) {
            state.activeTab = tab;
            const map = {
                revenue: ['tabBtnRevenue', 'tabPanelRevenue'],
                accrual: ['tabBtnAccrual', 'tabPanelAccrual'],
                input:   ['tabBtnInput',   'tabPanelInput'],
                library: ['tabBtnLibrary', 'tabPanelLibrary']
            };
            Object.keys(map).forEach(k => {
                document.getElementById(map[k][0]).classList.toggle('active', k === tab);
                document.getElementById(map[k][1]).style.display = (k === tab) ? 'block' : 'none';
            });

            if (tab === 'revenue') renderLinesTable();
            if (tab === 'accrual') renderAccrualTab();
            if (tab === 'input') renderInputSubTabBar();
            if (tab === 'library') { renderLibFields(); renderLibraryTable(); }
        }

        /* =========================================================
           VIEW / EDIT FORM MODE
        ========================================================= */
        function setFormMode(mode) {
            state.formMode = mode;
            document.getElementById('btnViewMode').classList.toggle('active', mode === 'view');
            document.getElementById('btnEditMode').classList.toggle('active', mode === 'edit');
            document.getElementById('linesModeBadge').textContent = mode === 'edit' ? 'Edit Mode' : 'View Mode';
            renderMetaFields();
            renderLinesTable();
        }

        function parseCustPrintNameOptions(rawNames, rawTitles) {
            const nameStr = String(rawNames || '').trim();
            if (!nameStr) return [];
            let parts = [];
            if (nameStr.includes(';') || /\r?\n/.test(nameStr)) {
                parts = nameStr.split(/[;\r\n]+/);
            } else if (nameStr.includes(',')) {
                parts = nameStr.split(',');
            } else {
                parts = [nameStr];
            }
            const cleanNames = parts
                .map(s => s.replace(/^\s*\d+\.\s*/, '').trim())
                .filter(Boolean);

            const titleStr = String(rawTitles || '').trim();
            let cleanTitles = [];
            if (titleStr) {
                let tParts = [];
                if (titleStr.includes(';') || /\r?\n/.test(titleStr)) {
                    tParts = titleStr.split(/[;\r\n]+/);
                } else {
                    tParts = [titleStr];
                }
                cleanTitles = tParts.map(s => s.replace(/^\s*\d+\.\s*/, '').trim()).filter(Boolean);
            }

            return cleanNames.map((n, idx) => ({
                name: n,
                title: titleStr ? (cleanTitles.length === cleanNames.length ? cleanTitles[idx] : (cleanTitles[0] || '')) : ''
            }));
        }

        function syncMetaFromCorrespondence(pCode) {
            const rec = (typeof libSavedList !== 'undefined' && Array.isArray(libSavedList))
                ? libSavedList.find(item => String(item.projectName || '').startsWith(`[${pCode}]`))
                : null;
            if (!rec) {
                state.meta = {
                    customerLegalName: '',
                    customerAddress: '',
                    workDescription: '',
                    poNumber: '',
                    ppnPercent: '11',
                    custPrintName: '',
                    custTitle: '',
                    subPrintName: '',
                    subTitle: '',
                    _rawCustPrintName: '',
                    _rawCustTitle: ''
                };
                return;
            }
            const opts = parseCustPrintNameOptions(rec.custPrintName, rec.custTitle);
            state.meta = {
                customerLegalName: rec.customerLegalName || '',
                customerAddress: rec.customerAddress || '',
                workDescription: rec.workDescription || '',
                poNumber: rec.poNumber || '',
                ppnPercent: rec.ppnPercent || '11',
                custPrintName: opts.length > 0 ? opts[0].name : (rec.custPrintName || ''),
                custTitle: rec.custTitle ? (opts.length > 0 ? opts[0].title : rec.custTitle) : '',
                subPrintName: rec.subPrintName || '',
                subTitle: rec.subTitle || '',
                _rawCustPrintName: rec.custPrintName || '',
                _rawCustTitle: rec.custTitle || ''
            };
        }

        function onRevenueCustPrintNameChange(selectedName) {
            state.meta.custPrintName = selectedName;
            const opts = parseCustPrintNameOptions(state.meta._rawCustPrintName, state.meta._rawCustTitle);
            const matched = opts.find(o => o.name === selectedName);
            if (matched) {
                state.meta.custTitle = state.meta._rawCustTitle ? (matched.title || '') : '';
            }
            renderMetaFields();
        }

        function renderMetaFields() {
            const containers = document.querySelectorAll('.bak-field-container');
            containers.forEach(c => {
                const key = c.getAttribute('data-field');
                const val = state.meta[key] || '';
                if (key === 'custPrintName') {
                    const opts = parseCustPrintNameOptions(state.meta._rawCustPrintName || val, state.meta._rawCustTitle || state.meta.custTitle);
                    if (opts.length > 1) {
                        const optionsHtml = opts.map(o => {
                            const sel = o.name === val ? 'selected' : '';
                            const safeVal = o.name.replace(/"/g, '&quot;');
                            return `<option value="${safeVal}" ${sel}>${o.name}</option>`;
                        }).join('');
                        c.innerHTML = `<select class="bak-field-input" onchange="onRevenueCustPrintNameChange(this.value)">${optionsHtml}</select>`;
                        return;
                    }
                }
                if (state.formMode === 'view') {
                    const display = val ? val : '—';
                    c.innerHTML = `<div class="bak-field-value ${val ? '' : 'is-empty'}">${display}</div>`;
                } else {
                    c.innerHTML = `<input type="text" class="bak-field-input" value="${val.replace(/"/g, '&quot;')}" placeholder="Masukkan..." oninput="state.meta['${key}']=this.value">`;
                }
            });
        }

        /* =========================================================
           LINES TABLE ($ REVENUE) — TERINTEGRASI DARI TAB INPUT DATA
        ========================================================= */
        const VARIANCE_OPTIONS = ['Deduction', 'Penalty', 'Shortage HC', 'Shortage Hour', 'Volume Shortage'];
        const revenueLineOverrides = {};

        function buildIntegratedRevenueLines() {
            const pCode = PROJECTS[state.projectIndex].code;
            const activeTabs = getEffectiveSupportFilesForRevenue(pCode);
            const rows = [];

            const HC_MAPPING = {
                'Total Agent Bahasa':  { item: 'Agent Bahasa - JKT (Production)', forecast: 5 * 6659045 },
                'Total Agent English': { item: 'Agent English - JKT (Production)', forecast: 5 * 6948392 },
                'Total Supervisor':    { item: 'SPV (Production)', forecast: 9393893 },
                'Trainer':             { item: 'Trainer (Production)', forecast: 2 * 6985566 },
                'Report Analyist':     { item: 'Report Analyst / MIS (Production)', forecast: 6487526 },
                'WFM':                 { item: 'WFM (Production)', forecast: 8953127 },
                'Manager':             { item: 'OM / Manager (Production)', forecast: 24144230 }
            };

            // 1. URUTAN PERTAMA: DATABASE HC (jika dicentang di project)
            if (activeTabs.includes('Database HC')) {
                HC_GROUPS.forEach(grp => {
                    const mapInfo = HC_MAPPING[grp.subtotalLabel] || { item: grp.subtotalLabel, forecast: 0 };
                    let sumQty = 0;
                    let sumActual = 0;
                    let resignNotes = [];
                    const basePrice = grp.rows[0] ? grp.rows[0].unitPrice : 0;

                    grp.rows.forEach(r => {
                        if (r.billable) {
                            const rate = Math.round((r.workingDays / 30) * 100) / 100;
                            sumQty = Math.round((sumQty + rate) * 100) / 100;
                            sumActual += rate * r.unitPrice;
                            if (r.lastDay) resignNotes.push(`${r.name} (${r.remarks || r.lastDay})`);
                        }
                    });

                    const key = `hc::${grp.subtotalLabel}`;
                    const ov = revenueLineOverrides[key] || {};
                    const qty = ov.qty !== undefined ? ov.qty : sumQty;
                    const unitPrice = ov.unitPrice !== undefined ? ov.unitPrice : basePrice;
                    const forecastAmount = ov.forecastAmount !== undefined ? ov.forecastAmount : mapInfo.forecast;
                    const actualOverride = ov.qty !== undefined || ov.unitPrice !== undefined ? (qty * unitPrice) : sumActual;

                    rows.push({
                        key,
                        category: 'Manpower (Database HC)',
                        item: mapInfo.item,
                        unitPrice,
                        forecastAmount,
                        qty,
                        unit: 'HC',
                        actualOverride,
                        reason: resignNotes.length ? `Resign tengah bulan: ${resignNotes.join(', ')}` : '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || ''
                    });
                });
            }

            // 2. TAB LAINNYA SESUAI URUTAN DI INPUT DATA
            activeTabs.forEach(tabName => {
                if (tabName === 'Database HC') return;

                if (tabName === 'Telco') {
                    let sumAmt = 0;
                    telcoRows.forEach(r => { sumAmt += Number(r.amount) || 0; });
                    const key = 'input::Telco';
                    const ov = revenueLineOverrides[key] || {};
                    const qty = ov.qty !== undefined ? ov.qty : telcoRows.length;
                    const unitPrice = ov.unitPrice !== undefined ? ov.unitPrice : (qty > 0 ? Math.round(sumAmt / qty) : 0);
                    const actualOverride = (ov.qty !== undefined || ov.unitPrice !== undefined) ? (qty * unitPrice) : sumAmt;
                    rows.push({
                        key,
                        category: 'Telco',
                        item: 'Telco CDR Usage (Input Telco)',
                        unitPrice,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : 500000,
                        qty,
                        unit: 'CDR',
                        actualOverride,
                        reason: actualOverride < 500000 ? 'Volume traffic Telco aktual di bawah PL Forecast' : '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || ''
                    });
                } else if (tabName === 'Overtime') {
                    let otHrs = 0, otAmt = 0;
                    if (overtimeMode === 'attach') {
                        otAmt = Number(document.getElementById('otCustomRekapNominal')?.value || 0);
                        otHrs = otAmt > 0 ? 1 : 0;
                    } else {
                        const otSum = typeof computeOvertimeSummary === 'function' ? computeOvertimeSummary() : { totalHours: 0, totalNominal: 0, matchedCount: 0 };
                        otAmt = otSum.totalNominal;
                        otHrs = otSum.totalHours > 0 ? otSum.totalHours : (otAmt > 0 ? Math.max(1, otSum.matchedCount) : 0);
                    }
                    const key = 'input::Overtime';
                    const ov = revenueLineOverrides[key] || {};
                    const qty = ov.qty !== undefined ? ov.qty : otHrs;
                    const unitPrice = ov.unitPrice !== undefined ? ov.unitPrice : (qty > 0 ? Math.round(otAmt / qty) : 0);
                    const actualOverride = (ov.qty !== undefined || ov.unitPrice !== undefined) ? (qty * unitPrice) : otAmt;
                    rows.push({
                        key,
                        category: 'Overtime',
                        item: 'Overtime Implemented (Input Overtime)',
                        unitPrice,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : 200000,
                        qty,
                        unit: 'HOURS',
                        actualOverride,
                        reason: actualOverride < 200000 ? 'Realisasi jam lembur lebih rendah dari PL Forecast' : '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || ''
                    });
                } else if (tabName === 'Notice Invoice Temu') {
                    const annAmt = temuState.annotator.kpiRatio * temuState.annotator.pricePerHour * temuState.annotator.effectiveHours;
                    const tlAmt = temuState.tl.kpiRatio * temuState.tl.pricePerHour * temuState.tl.effectiveHours;
                    const dedTotal = temuState.deductions.reduce((s, d) => s + (d.qty * d.amountPerCase), 0);
                    const usdTotal = annAmt + tlAmt - dedTotal;
                    const idrRate = getGfMonthAvg(10) || 17975.77;
                    const idrTotal = Math.round(usdTotal * idrRate);
                    const key = 'input::Notice Invoice Temu';
                    const ov = revenueLineOverrides[key] || {};
                    rows.push({
                        key,
                        category: 'Settlement',
                        item: `Notice Invoice Temu ($${fmtUsd(usdTotal)})`,
                        unitPrice: ov.unitPrice !== undefined ? ov.unitPrice : idrTotal,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : Math.round(idrTotal * 1.05),
                        qty: ov.qty !== undefined ? ov.qty : 1,
                        unit: 'LS',
                        reason: 'Selisih kurs & KPI ratio settlement bill',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || ''
                    });
                } else if (tabName === 'Google Finance Exchange Rate') {
                    const avgNov = Math.round(getGfMonthAvg(10) || 17976);
                    const key = 'input::Google Finance Exchange Rate';
                    const ov = revenueLineOverrides[key] || {};
                    rows.push({
                        key,
                        category: 'Reference Rate',
                        item: 'Google Finance Exchange Rate (1 USD to IDR)',
                        unitPrice: ov.unitPrice !== undefined ? ov.unitPrice : avgNov,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : avgNov,
                        qty: ov.qty !== undefined ? ov.qty : 1,
                        unit: 'USD/IDR',
                        reason: '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || 'Kurs acuan rata-rata bulanan'
                    });
                } else if (SYNC_TRANSFORCE_TABS.includes(tabName)) {
                    const key = `input::${tabName}`;
                    const ov = revenueLineOverrides[key] || {};
                    rows.push({
                        key,
                        category: 'Workforce Sync',
                        item: `${tabName} (Sync From TransForce)`,
                        unitPrice: ov.unitPrice !== undefined ? ov.unitPrice : 0,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : 0,
                        qty: ov.qty !== undefined ? ov.qty : 0,
                        unit: 'UNIT',
                        reason: '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || 'Sync From TransForce (Workforce Modul)'
                    });
                } else if (tabName === 'Traffic WABA') {
                    const wabaTot = wabaQuoteRows.reduce((s, r) => s + ((Number(r.unitPrice) || 0) * (Number(r.qty) || 0)), 0);
                    const key = 'input::Traffic WABA';
                    const ov = revenueLineOverrides[key] || {};
                    const defaultForecast = 9600000;
                    const actualOverride = (ov.qty !== undefined || ov.unitPrice !== undefined)
                        ? ((ov.qty !== undefined ? ov.qty : 1) * (ov.unitPrice !== undefined ? ov.unitPrice : wabaTot))
                        : wabaTot;
                    rows.push({
                        key,
                        category: 'Traffic WABA',
                        item: 'WABA API & Set Up Cost (Input Traffic WABA)',
                        unitPrice: ov.unitPrice !== undefined ? ov.unitPrice : wabaTot,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : defaultForecast,
                        qty: ov.qty !== undefined ? ov.qty : 1,
                        unit: 'LS',
                        actualOverride,
                        reason: actualOverride < defaultForecast ? 'Selisih volume pesan delivered WABA vs PL Forecast' : '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || `${wabaQuoteRows.length} item quotation (${wabaRawRows.length} raw log)`
                    });
                } else {
                    // Semua Support File lainnya (Reimbursement, Allowance, BAST, dll.)
                    const attached = customSupportPreviewMap[tabName];
                    const rowCount = attached && attached.kind === 'excel'
                        ? (attached.sheets[attached.sheetIdx || 0]?.rows.length || 0)
                        : (attached ? 1 : 0);
                    const defaultForecast = tabName === 'Traffic WABA' ? 1200000 : 0;
                    const defaultUnitPrice = tabName === 'Traffic WABA' && rowCount > 0 ? 800 : 0;
                    const key = `input::${tabName}`;
                    const ov = revenueLineOverrides[key] || {};
                    const qty = ov.qty !== undefined ? ov.qty : rowCount;
                    const unitPrice = ov.unitPrice !== undefined ? ov.unitPrice : defaultUnitPrice;
                    rows.push({
                        key,
                        category: tabName === 'Traffic WABA' ? 'Traffic WABA' : 'Additional Support',
                        item: `${tabName}${attached ? ` (${attached.fileName})` : ''}`,
                        unitPrice,
                        forecastAmount: ov.forecastAmount !== undefined ? ov.forecastAmount : defaultForecast,
                        qty,
                        unit: tabName === 'Traffic WABA' ? 'MSG' : 'FILE',
                        reason: (!attached && defaultForecast > 0) ? 'File Traffic WABA belum di-attach / volume aktual 0' : '',
                        varianceType: ov.varianceType || '',
                        notes: ov.notes || (attached ? `Attached: ${attached.fileName}` : 'Belum ada file di-attach')
                    });
                }
            });

            state.lines = rows;
            return rows;
        }

        function getAutoVarianceReason(row, gap) {
            if (gap === 0) return '';
            if (row.reason) return row.reason;
            if (gap < 0) return 'Staff resign di tengah bulan (amount pro-rate berkurang)';
            return 'Penambahan realisasi aktual melebihi forecast';
        }

        function renderLinesTable() {
            const lines = buildIntegratedRevenueLines();
            const tbody = document.getElementById('linesTableBody');
            const tfoot = document.getElementById('linesTableFoot');
            let sumForecast = 0;
            let sumActual = 0;

            tbody.innerHTML = lines.map((row, idx) => {
                const actual = row.actualOverride !== undefined ? row.actualOverride : (row.unitPrice * row.qty);
                const gap = actual - row.forecastAmount;
                sumForecast += row.forecastAmount;
                sumActual += actual;

                let gapClass = 'td-gap-zero';
                let gapText = '0';
                if (gap > 0) { gapClass = 'td-gap-pos'; gapText = '+' + fmtIdr(gap); }
                else if (gap < 0) { gapClass = 'td-gap-neg'; gapText = '-' + fmtIdr(Math.abs(gap)); }

                const autoReason = getAutoVarianceReason(row, gap);
                const selectedVar = row.varianceType || '';

                const priceCell = state.formMode === 'edit'
                    ? `<input type="number" class="tbl-inline-input" value="${row.unitPrice}" onchange="updateLine(${idx}, 'unitPrice', Number(this.value))">`
                    : fmtIdr(row.unitPrice);

                const qtyCell = state.formMode === 'edit'
                    ? `<input type="number" step="0.1" class="tbl-inline-input" style="width:64px" value="${row.qty}" onchange="updateLine(${idx}, 'qty', Number(this.value))">`
                    : row.qty;

                const dropdownCell = gap !== 0
                    ? `<select class="tbl-inline-text" style="width: 145px; padding: 4px 8px; cursor: pointer;" onchange="updateLine(${idx}, 'varianceType', this.value)">
                        <option value="">-- Pilih --</option>
                        ${VARIANCE_OPTIONS.map(opt => `<option value="${opt}" ${selectedVar === opt ? 'selected' : ''}>${opt}</option>`).join('')}
                    </select>`
                    : `<span class="td-muted">—</span>`;

                const notesCell = state.formMode === 'edit'
                    ? `<input type="text" class="tbl-inline-text" value="${row.notes}" placeholder="Catatan..." onchange="updateLine(${idx}, 'notes', this.value)">`
                    : (row.notes || '—');

                return `
                    <tr>
                        <td>${row.category}</td>
                        <td class="fw-semibold text-dark">${row.item}</td>
                        <td class="td-num">${priceCell}</td>
                        <td class="td-forecast">${fmtIdr(row.forecastAmount)}</td>
                        <td class="td-num">${qtyCell}</td>
                        <td>${row.unit}</td>
                        <td class="td-actual">${fmtIdr(actual)}</td>
                        <td class="${gapClass}">${gapText}</td>
                        <td>${dropdownCell}</td>
                        <td class="${autoReason ? 'text-dark' : 'td-muted'}">${autoReason || '—'}</td>
                        <td class="${row.notes ? '' : 'td-muted'}">${notesCell}</td>
                    </tr>
                `;
            }).join('');

            const totalGap = sumActual - sumForecast;
            const totalGapStr = totalGap > 0 ? '+' + fmtIdr(totalGap) : (totalGap < 0 ? '-' + fmtIdr(Math.abs(totalGap)) : '0');
            const totalGapCls = totalGap > 0 ? 'td-gap-pos' : (totalGap < 0 ? 'td-gap-neg' : 'td-gap-zero');

            tfoot.innerHTML = `
                <tr>
                    <td colspan="3" class="text-end text-muted" style="font-size: 11px; letter-spacing: 0.5px;">TOTAL SUMMARY</td>
                    <td class="td-forecast">${fmtIdr(sumForecast)}</td>
                    <td colspan="2"></td>
                    <td class="td-actual">${fmtIdr(sumActual)}</td>
                    <td class="${totalGapCls}">${totalGapStr}</td>
                    <td colspan="3"></td>
                </tr>
            `;

            document.getElementById('linesItemCount').textContent = `${lines.length} items`;

            const ppnPct = Number(state.meta.ppnPercent || 11);
            const ppnAmt = Math.round(sumActual * (ppnPct / 100));
            const grandTotal = sumActual + ppnAmt;
            const gapBg = totalGap < 0 ? '#FFF1F2' : (totalGap > 0 ? '#F0FDF4' : '#F8FAFC');
            const gapBorder = totalGap < 0 ? '#FECDD3' : (totalGap > 0 ? '#BBF7D0' : '#E2E8F0');
            const gapColor = totalGap < 0 ? '#DC2626' : (totalGap > 0 ? '#16A34A' : '#64748B');

            document.getElementById('revenueSummaryBox').innerHTML = `
                <div class="row g-4 align-items-start">
                    <div class="col-md-6 d-flex flex-column gap-2">
                        <div class="d-flex justify-content-between align-items-center">
                            <span class="text-muted" style="font-size: 12px;">Forecast Amount (IDR)</span>
                            <span style="min-width: 170px; text-align: right; background: #EFF6FF; border: 1px solid #BFDBFE; color: #0369A1; font-weight: 700; font-size: 12.5px; padding: 6px 14px; border-radius: 8px; font-variant-numeric: tabular-nums;">${fmtIdr(sumForecast)}</span>
                        </div>
                        <div class="d-flex justify-content-between align-items-center">
                            <span class="text-muted" style="font-size: 12px;">Gap (Forecast vs Actual)</span>
                            <span style="min-width: 170px; text-align: right; background: ${gapBg}; border: 1px solid ${gapBorder}; color: ${gapColor}; font-weight: 700; font-size: 12.5px; padding: 6px 14px; border-radius: 8px; font-variant-numeric: tabular-nums;">${totalGapStr}</span>
                        </div>
                    </div>
                    <div class="col-md-6 d-flex flex-column gap-2">
                        <div class="d-flex justify-content-between align-items-center">
                            <span class="text-muted" style="font-size: 12px;">Subtotal (pre-tax) (IDR)</span>
                            <span style="min-width: 170px; text-align: right; background: #F8FAFC; border: 1px solid #E2E8F0; color: #1E293B; font-weight: 700; font-size: 12.5px; padding: 6px 14px; border-radius: 8px; font-variant-numeric: tabular-nums;">${fmtIdr(sumActual)}</span>
                        </div>
                        <div class="d-flex justify-content-between align-items-center">
                            <span class="text-muted" style="font-size: 12px;">PPN (${ppnPct}%) (IDR)</span>
                            <span style="min-width: 170px; text-align: right; background: #F8FAFC; border: 1px solid #E2E8F0; color: #1E293B; font-weight: 700; font-size: 12.5px; padding: 6px 14px; border-radius: 8px; font-variant-numeric: tabular-nums;">${fmtIdr(ppnAmt)}</span>
                        </div>
                        <div class="d-flex justify-content-between align-items-center">
                            <span class="fw-bold text-dark" style="font-size: 12.5px;">Total Amount (IDR)</span>
                            <span style="min-width: 170px; text-align: right; background: #F0FDFA; border: 1px solid #99F6E4; color: #0F766E; font-weight: 800; font-size: 13px; padding: 7px 14px; border-radius: 8px; font-variant-numeric: tabular-nums;">${fmtIdr(grandTotal)}</span>
                        </div>
                    </div>
                </div>
            `;
        }

        function updateLine(idx, field, val) {
            const row = state.lines[idx];
            if (!row) return;
            if (!revenueLineOverrides[row.key]) revenueLineOverrides[row.key] = {};
            revenueLineOverrides[row.key][field] = val;
            renderLinesTable();
        }

        /* =========================================================
           ACTUAL VS ACCRUAL TAB
        ========================================================= */
        function renderAccrualTab() {
            buildIntegratedRevenueLines();
            const p = PROJECTS[state.projectIndex];
            document.getElementById('accrualProjectHeader').textContent = `[${p.code}] ${p.name} · ${state.month} ${state.year}`;
            document.getElementById('accrualCountBadge').textContent = `${state.lines.length} items`;

            let totalAccrual = 0, totalActual = 0, matchedCount = 0;
            const rowsHtml = state.lines.map(r => {
                const actual = r.actualOverride !== undefined ? r.actualOverride : (r.unitPrice * r.qty);
                const accrual = r.forecastAmount;
                const diff = actual - accrual;
                totalAccrual += accrual;
                totalActual += actual;
                if (diff === 0) matchedCount++;

                const pct = accrual > 0 ? ((diff / accrual) * 100).toFixed(1) + '%' : (actual > 0 ? '+100%' : '0.0%');
                const diffCls = diff > 0 ? 'td-gap-pos' : (diff < 0 ? 'td-gap-neg' : 'td-gap-zero');
                const diffTxt = diff > 0 ? '+' + fmtIdr(diff) : (diff < 0 ? '-' + fmtIdr(Math.abs(diff)) : '0');
                const statusBadge = diff === 0
                    ? '<span class="status-badge status-approved">Matched</span>'
                    : (diff > 0 ? '<span class="status-badge status-generated">Over Accrual</span>' : '<span class="status-badge status-review">Under Accrual</span>');

                return `
                    <tr>
                        <td>${r.category}</td>
                        <td class="fw-semibold text-dark">${r.item}</td>
                        <td class="td-forecast">${fmtIdr(accrual)}</td>
                        <td class="td-actual">${fmtIdr(actual)}</td>
                        <td class="${diffCls}">${diffTxt}</td>
                        <td class="td-num">${pct}</td>
                        <td>${statusBadge}</td>
                        <td class="${r.reason ? '' : 'td-muted'}">${r.reason || '—'}</td>
                    </tr>
                `;
            }).join('');

            document.getElementById('accrualTableBody').innerHTML = rowsHtml;

            const netGap = totalActual - totalAccrual;
            const matchRate = Math.round((matchedCount / state.lines.length) * 100);
            document.getElementById('accrualKpiGrid').innerHTML = `
                <div class="kpi-card">
                    <div class="kpi-label">Total PL Forecast (Accrual)</div>
                    <div class="kpi-val text-primary">Rp ${fmtIdr(totalAccrual)}</div>
                    <div class="kpi-sub">Baseline TransFORCE</div>
                </div>
                <div class="kpi-card">
                    <div class="kpi-label">Total Actual BAK</div>
                    <div class="kpi-val" style="color: #0F766E;">Rp ${fmtIdr(totalActual)}</div>
                    <div class="kpi-sub">Siap ditagihkan (Excl. PPN)</div>
                </div>
                <div class="kpi-card">
                    <div class="kpi-label">Net Variance (Actual vs Accrual)</div>
                    <div class="kpi-val ${netGap >= 0 ? 'text-success' : 'text-danger'}">${netGap >= 0 ? '+' : '-'}Rp ${fmtIdr(Math.abs(netGap))}</div>
                    <div class="kpi-sub">${totalAccrual > 0 ? ((netGap / totalAccrual) * 100).toFixed(2) : 0}% selisih</div>
                </div>
                <div class="kpi-card">
                    <div class="kpi-label">Item Match Rate</div>
                    <div class="kpi-val">${matchRate}%</div>
                    <div class="kpi-sub">${matchedCount} dari ${state.lines.length} item sesuai</div>
                </div>
            `;
        }

        function exportAccrualCsv() {
            let csv = 'Category,Item,Accrual,Actual,Variance\n';
            state.lines.forEach(r => {
                const actual = r.unitPrice * r.qty;
                csv += `"${r.category}","${r.item}",${r.forecastAmount},${actual},${actual - r.forecastAmount}\n`;
            });
            const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
            const a = document.createElement('a');
            a.href = URL.createObjectURL(blob);
            a.download = `Actual_vs_Accrual_${PROJECTS[state.projectIndex].code}_${state.month}${state.year}.csv`;
            a.click();
            showToast('File CSV Actual vs Accrual berhasil diunduh');
        }

        /* =========================================================
           INPUT DATA TAB (FORMAT HC MANAGEMENT.XLSX)
        ========================================================= */
        let hcMode = 'view';
        const HC_GROUPS = [
            {
                subtotalLabel: 'Total Agent Bahasa',
                rows: [
                    { no: 1, nik: '2251816', name: 'Aris Vangki Arsandi', position: 'Agent', language: 'Bahasa', channel: 'Email', status: 'Active', joinDate: '05-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6659045, billable: 1, nonBillable: 0 },
                    { no: 2, nik: '2251827', name: 'Belinda Merlansyah Suendi', position: 'Agent', language: 'Bahasa', channel: 'Email', status: 'Active', joinDate: '05-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6659045, billable: 1, nonBillable: 0 },
                    { no: 3, nik: '2251809', name: 'Retno Utami', position: 'Agent', language: 'Bahasa', channel: 'Email', status: 'Active', joinDate: '05-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6659045, billable: 1, nonBillable: 0 },
                    { no: 4, nik: '2251805', name: 'Hanum Fausianisa', position: 'Agent', language: 'Bahasa', channel: 'Email', status: 'Active', joinDate: '05-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6659045, billable: 1, nonBillable: 0 },
                    { no: 5, nik: '2251812', name: 'Muhamad Fahmi Sufyanto', position: 'Agent', language: 'Bahasa', channel: 'Email', status: 'Active', joinDate: '05-Jan-26', lastDay: '27-Sep-26', remarks: 'Last Day 27-Sep-26', workingDays: 27, unitPrice: 6659045, billable: 1, nonBillable: 0 }
                ]
            },
            {
                subtotalLabel: 'Total Agent English',
                rows: [
                    { no: 1, nik: '2260084', name: 'Annisa Nur Fitriani', position: 'Agent', language: 'English', channel: 'Whatsapp', status: 'Active', joinDate: '12-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6948392, billable: 1, nonBillable: 0 },
                    { no: 2, nik: '2260091', name: 'Muhammad Reynaldi Hernanda', position: 'Agent', language: 'English', channel: 'Whatsapp', status: 'Active', joinDate: '12-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6948392, billable: 1, nonBillable: 0 },
                    { no: 3, nik: '2260082', name: 'Meilina', position: 'Agent', language: 'English', channel: 'Whatsapp', status: 'Active', joinDate: '12-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6948392, billable: 1, nonBillable: 0 },
                    { no: 4, nik: '2260104', name: 'Ros Anjelita Wau', position: 'Agent', language: 'English', channel: 'Whatsapp', status: 'Active', joinDate: '12-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6948392, billable: 1, nonBillable: 0 },
                    { no: 5, nik: '2260080', name: 'Lathifah Budi Wirastuti', position: 'Agent', language: 'English', channel: 'Whatsapp', status: 'Active', joinDate: '12-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6948392, billable: 1, nonBillable: 0 }
                ]
            },
            {
                subtotalLabel: 'Total Supervisor',
                rows: [
                    { no: 1, nik: '2200293', name: 'Chyntia Ayoe Islam Susila', position: 'Supervisor', language: 'English', channel: 'All', status: 'Active', joinDate: '01-Feb-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 9393893, billable: 1, nonBillable: 0 }
                ]
            },
            {
                subtotalLabel: 'Trainer',
                rows: [
                    { no: 1, nik: '2260108', name: 'Dinda Ayu Zalshadilla', position: 'Trainer', language: 'Bahasa', channel: 'All', status: 'Active', joinDate: '12-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6985566, billable: 1, nonBillable: 0 },
                    { no: 1, nik: '2241980', name: 'Odystia Zuliantina', position: 'Trainer', language: 'English', channel: 'All', status: 'Active', joinDate: '12-Jan-26', lastDay: '15-Sep-26', remarks: 'Last Day 15-Sep-26', workingDays: 15, unitPrice: 6985566, billable: 1, nonBillable: 0 }
                ]
            },
            {
                subtotalLabel: 'Report Analyist',
                rows: [
                    { no: 1, nik: '2260039', name: 'Dewi Fauziani', position: 'Report Analyist', language: 'Bahasa', channel: 'All', status: 'Active', joinDate: '05-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 6487526, billable: 1, nonBillable: 0 }
                ]
            },
            {
                subtotalLabel: 'WFM',
                rows: [
                    { no: 1, nik: '2242796', name: 'Novi Aryani', position: 'WFM', language: 'English', channel: 'All', status: 'Active', joinDate: '05-Jan-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 8953127, billable: 1, nonBillable: 0 }
                ]
            },
            {
                subtotalLabel: 'Manager',
                rows: [
                    { no: 1, nik: '2260857', name: 'Mokhamad Munawar', position: 'Manager', language: 'English', channel: 'All', status: 'Active', joinDate: '01-Apr-26', lastDay: '', remarks: '', workingDays: 30, unitPrice: 24144230, billable: 1, nonBillable: 0 }
                ]
            }
        ];

        function fmtDecimalId(num) {
            return Number(num).toLocaleString('id-ID', { minimumFractionDigits: 0, maximumFractionDigits: 1 });
        }

        let inputSubTab = 'hc';
        const TELCO_DATA = [
            { category: 'Telco - Subscription', item: 'Data Package for Number 08111 660 770 (Monthly)', identifier: '08111 660 770', unitPrice: 150000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Data Package for Number 08111 947 111 (Monthly)', identifier: '08111 947 111', unitPrice: 150000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Data Package for Number 082 11130 4455 (Monthly)', identifier: '082 11130 4455', unitPrice: 150000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Dedicated WA Business Initiative Server (Monthly)', identifier: 'WABA-SRV-01', unitPrice: 1750000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Monthly Telco (Split Charging 0804 & Outbound Call) (Monthly)', identifier: '0804-1500-xxx', unitPrice: 5000000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Mystery Shopping - Masking Number (Monthly)', identifier: 'MASK-01', unitPrice: 50000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Rental and Maintenance Fee IVR to WA Server (Monthly)', identifier: 'IVR-WA-01', unitPrice: 3000000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'Subscription Cost (Monthly)', identifier: 'SUB-MONTHLY', unitPrice: 2500000, qty: 1, unit: 'UNIT', remarks: '' },
            { category: 'Telco - Subscription', item: 'TransCXP (Monthly)', identifier: 'TCXP-LIC', unitPrice: 1200000, qty: 1, unit: 'UNIT', remarks: '1 Seat Active' }
        ];

        const WABA_DATA = [
            { category: 'Business Initiated (Utility)', item: 'Business Initiate Traffic Monthly (Monthly)', rate: 800, volume: 1, unit: 'UNIT', remarks: 'Meta WABA Utility' },
            { category: 'Business Initiated (Marketing)', item: 'Broadcast Promo & Campaign WABA', rate: 800, volume: 0, unit: 'MSG', remarks: '' },
            { category: 'Business Initiated (Authentication)', item: 'OTP & Verification Traffic WABA', rate: 650, volume: 0, unit: 'MSG', remarks: '' },
            { category: 'User Initiated (Service)', item: 'Inbound Customer Care Session', rate: 0, volume: 0, unit: 'SESSION', remarks: 'Free tier / Included' }
        ];

        const SUPPORT_FILE_MASTER = [
            'Allowance',
            'Approval',
            'BAST',
            'Database HC',
            'Google Finance Exchange Rate',
            'KPI Support File',
            'Monthly Report',
            'Notice Invoice Temu',
            'Overtime',
            'Penalty / Financial Lost',
            'PKWT Compensation',
            'Proforma Invoice',
            'Purchase Order',
            'Quotation',
            'Reimbursement',
            'Rooster',
            'Schedule',
            'Telco',
            'Telco traffic Gaharu',
            'Traffic WABA'
        ];

        const projectBakServices = {
            '031102': [
                { id: 'svc-1', name: 'Inbound Contact Center (BAK 1)', supportFiles: ['Database HC', 'Telco', 'Overtime'] },
                { id: 'svc-2', name: 'WABA Official & Scheduler (BAK 2)', supportFiles: ['Traffic WABA', 'Quotation'] },
                { id: 'svc-3', name: 'Reimbursement & Support (BAK 3)', supportFiles: ['Reimbursement', 'BAST'] }
            ],
            '039301': [
                { id: 'svc-1', name: 'Customer Care Operational (BAK 1)', supportFiles: ['Database HC', 'Overtime', 'KPI Support File'] }
            ],
            '033106': [
                { id: 'svc-1', name: 'Daikin Service Center (BAK 1)', supportFiles: ['Database HC', 'Telco', 'Overtime'] }
            ],
            '022988': [
                { id: 'svc-1', name: 'Labour Supply (BAK 1)', supportFiles: ['Database HC', 'Allowance', 'Overtime'] }
            ]
        };

        let activeServiceId = 'svc-1';
        let revenueServiceFilter = 'svc-1';
        let supSelectedServiceId = 'svc-1';

        function getProjectServices(pCode) {
            if (!projectBakServices[pCode] || !projectBakServices[pCode].length) {
                projectBakServices[pCode] = [{ id: 'svc-1', name: 'General Operational (BAK 1)', supportFiles: ['Database HC'] }];
            }
            return projectBakServices[pCode];
        }

        function getActiveServiceObj(pCode) {
            const svcs = getProjectServices(pCode);
            return svcs.find(s => s.id === activeServiceId) || svcs[0];
        }

        function getEffectiveSupportFilesForRevenue(pCode) {
            const svcs = getProjectServices(pCode);
            if (revenueServiceFilter === '__ALL__') {
                const union = [];
                svcs.forEach(s => (s.supportFiles || []).forEach(f => { if (!union.includes(f)) union.push(f); }));
                return union;
            }
            const found = svcs.find(s => s.id === revenueServiceFilter) || getActiveServiceObj(pCode);
            return found ? (found.supportFiles || []) : [];
        }

        function renderServiceSelectors() {
            const pCode = PROJECTS[state.projectIndex].code;
            const svcs = getProjectServices(pCode);
            if (!svcs.some(s => s.id === activeServiceId)) activeServiceId = svcs[0].id;
            if (revenueServiceFilter !== '__ALL__' && !svcs.some(s => s.id === revenueServiceFilter)) revenueServiceFilter = activeServiceId;

            const inSel = document.getElementById('inServiceSelect');
            if (inSel) {
                inSel.innerHTML = svcs.map(s => `<option value="${s.id}" ${s.id === activeServiceId ? 'selected' : ''}>${s.name} (${s.supportFiles.length} file)</option>`).join('');
            }
            const revSel = document.getElementById('revServiceSelect');
            if (revSel) {
                revSel.innerHTML = svcs.map(s => `<option value="${s.id}" ${s.id === revenueServiceFilter ? 'selected' : ''}>${s.name}</option>`).join('')
                    + (svcs.length > 1 ? `<option value="__ALL__" ${revenueServiceFilter === '__ALL__' ? 'selected' : ''}>All Services (Rekap ${svcs.length} BAK)</option>` : '');
            }
        }

        function onInputServiceChange(svcId) {
            activeServiceId = svcId;
            revenueServiceFilter = svcId;
            renderServiceSelectors();
            renderInputSubTabBar();
            if (typeof renderLinesTable === 'function') renderLinesTable();
        }

        function onRevenueServiceChange(val) {
            revenueServiceFilter = val;
            if (val !== '__ALL__') {
                activeServiceId = val;
                renderServiceSelectors();
                renderInputSubTabBar();
            }
            if (typeof renderLinesTable === 'function') renderLinesTable();
        }

        let activeInputSupportName = 'Database HC';

        function renderInputSubTabBar() {
            const pCode = PROJECTS[state.projectIndex].code;
            const svc = getActiveServiceObj(pCode);
            const list = svc ? (svc.supportFiles || []) : [];
            renderServiceSelectors();
            if (list.length && !list.includes(activeInputSupportName)) {
                activeInputSupportName = list[0];
            }

            const bar = document.getElementById('inputSubTabBar');
            if (!bar) return;

            const buttonsHtml = list.length
                ? list.map(name => {
                    const isActive = name === activeInputSupportName ? 'active' : '';
                    const safeName = name.replace(/'/g, "\\'");
                    return `<button type="button" class="nav-pill-btn ${isActive}" onclick="switchInputDataSubTab('${safeName}')">${name}</button>`;
                }).join('')
                : `<span class="text-muted small px-2">Belum ada Support File yang dicentang di Library BAK &rarr; Additional Support File Master</span>`;

            bar.innerHTML = `
                <div class="breadcrumb-label" style="font-size: 11px;">
                    INPUT DATA <i class="bi bi-chevron-right" style="font-size: 9px;"></i>
                </div>
                ${buttonsHtml}
            `;

            showInputSupportPanel(activeInputSupportName, list.length > 0);
        }

        function submitInputDataToRevenue() {
            renderLinesTable();
            switchBakTab('revenue');
            showToast('Perubahan Input Data berhasil di-submit dan di-reflect ke tab $ Revenue');
        }

        function switchInputDataSubTab(name) {
            activeInputSupportName = name;
            renderInputSubTabBar();
        }

        const SYNC_TRANSFORCE_TABS = ['Schedule', 'Rooster'];

        function showInputSupportPanel(name, hasAny) {
            const hcEl = document.getElementById('inputSubPanelHc');
            const syncEl = document.getElementById('inputSubPanelSync');
            const telcoEl = document.getElementById('inputSubPanelTelco');
            const wabaEl = document.getElementById('inputSubPanelWaba');
            const temuEl = document.getElementById('inputSubPanelTemu');
            const gfEl = document.getElementById('inputSubPanelGoogleFinance');
            const otEl = document.getElementById('inputSubPanelOvertime');
            const customEl = document.getElementById('inputSubPanelCustom');

            hcEl.style.display = 'none';
            if (syncEl) syncEl.style.display = 'none';
            telcoEl.style.display = 'none';
            wabaEl.style.display = 'none';
            if (temuEl) temuEl.style.display = 'none';
            if (gfEl) gfEl.style.display = 'none';
            if (otEl) otEl.style.display = 'none';
            customEl.style.display = 'none';

            if (!hasAny) return;

            if (name === 'Database HC') {
                hcEl.style.display = 'block';
                renderHcTable();
            } else if (SYNC_TRANSFORCE_TABS.includes(name)) {
                if (syncEl) {
                    syncEl.style.display = 'block';
                    document.getElementById('syncPanelTitle').textContent = name;
                }
            } else if (name === 'Telco') {
                telcoEl.style.display = 'block';
                renderTelcoTable();
            } else if (name === 'Traffic WABA') {
                wabaEl.style.display = 'block';
                renderWabaTable();
            } else if (name === 'Overtime') {
                if (otEl) otEl.style.display = 'block';
                setOvertimeMode(overtimeMode);
            } else if (name === 'Notice Invoice Temu') {
                if (temuEl) temuEl.style.display = 'block';
                renderTemuInvoice();
            } else if (name === 'Google Finance Exchange Rate') {
                if (gfEl) gfEl.style.display = 'block';
                renderGoogleFinance();
            } else {
                customEl.style.display = 'block';
                document.getElementById('customSubTitle').textContent = name;
                document.getElementById('customDropTitle').textContent = `Attach Gambar & File — ${name}`;
                document.getElementById('customPreviewTitle').textContent = `Preview Data ${name}`;
                renderCustomSupportPreview(name);
            }
        }

        const customSupportPreviewMap = {};
        const EXCEL_PAGE_SIZE = 25;

        function renderExcelPreviewTable(headEl, bodyEl, headers, rows, startNo) {
            const hasNoCol = headers.length > 0 && /^(no\.?|#)$/i.test(String(headers[0] || '').trim());
            const noTh = hasNoCol ? '' : '<th style="width: 50px;">No.</th>';
            const colCount = headers.length + (hasNoCol ? 0 : 1);
            const offset = startNo || 0;

            headEl.innerHTML = `<tr>${noTh}${headers.map(h => `<th>${h || 'Kolom'}</th>`).join('')}</tr>`;
            bodyEl.innerHTML = rows.length
                ? rows.map((r, i) => {
                    const noTd = hasNoCol ? '' : `<td class="text-muted">${offset + i + 1}</td>`;
                    return `<tr>${noTd}${headers.map((_, ci) => `<td>${r[ci] !== undefined && r[ci] !== '' ? r[ci] : '—'}</td>`).join('')}</tr>`;
                }).join('')
                : `<tr><td colspan="${colCount}" class="text-center text-muted py-4">File kosong.</td></tr>`;
        }

        function changeCustomPreviewPage(delta) {
            const data = customSupportPreviewMap[activeInputSupportName];
            if (!data) return;
            const next = (data.page || 1) + delta;
            if (next < 1 || next > (data.totalPages || 1)) return;
            data.page = next;
            renderCustomSupportPreview(activeInputSupportName);
        }

        function switchCustomExcelSheet(sheetIdx) {
            const data = customSupportPreviewMap[activeInputSupportName];
            if (!data || data.kind !== 'excel') return;
            data.sheetIdx = sheetIdx;
            data.page = 1;
            const sh = data.sheets[sheetIdx];
            data.totalPages = Math.max(1, Math.ceil(sh.rows.length / EXCEL_PAGE_SIZE));
            renderCustomSupportPreview(activeInputSupportName);
        }

        function renderCustomSupportPreview(name) {
            const data = customSupportPreviewMap[name];
            const res = document.getElementById('customUploadResult');
            const wrap = document.getElementById('customPreviewContentWrap');
            const cntBadge = document.getElementById('customPreviewCountBadge');
            const fileBadge = document.getElementById('customPreviewFileBadge');
            const clearBtn = document.getElementById('btnClearCustomFile');
            const pager = document.getElementById('customPreviewPager');
            const pageInd = document.getElementById('customPageIndicator');
            const sheetTabs = document.getElementById('customPreviewSheetTabs');

            if (!data) {
                if (clearBtn) clearBtn.style.display = 'none';
                if (pager) pager.style.display = 'none';
                if (sheetTabs) sheetTabs.style.setProperty('display', 'none', 'important');
                res.style.display = 'none';
                cntBadge.textContent = '0 halaman';
                fileBadge.textContent = 'No File';
                wrap.innerHTML = `
                    <table class="lines-table">
                        <thead><tr><th style="width: 50px;">No.</th><th>Kolom Data</th></tr></thead>
                        <tbody><tr><td colspan="2" class="text-center text-muted py-4" style="font-size: 12px;">Belum ada file yang di-attach untuk di-preview.</td></tr></tbody>
                    </table>`;
                return;
            }

            if (clearBtn) clearBtn.style.display = 'inline-flex';
            res.style.display = 'block';
            res.innerHTML = `<div class="alert alert-success py-2 px-3 mb-0" style="font-size: 12.5px;"><i class="bi bi-check-circle-fill me-2"></i><strong>${data.fileName}</strong> berhasil di-attach untuk <strong>${name}</strong>.</div>`;
            fileBadge.textContent = data.fileName;

            if (sheetTabs) sheetTabs.style.setProperty('display', 'none', 'important');

            if (data.kind === 'image') {
                if (pager) pager.style.display = 'none';
                cntBadge.textContent = '1 gambar';
                wrap.innerHTML = `
                    <div class="p-4 text-center bg-light">
                        <img src="${data.dataUrl}" alt="${data.fileName}" style="max-width: 100%; max-height: 520px; border-radius: 10px; border: 1px solid #E2E8F0; box-shadow: 0 2px 8px rgba(15,23,42,0.08);">
                    </div>`;
                return;
            }

            if (data.kind === 'pdf') {
                cntBadge.textContent = `${data.totalPages} halaman`;
                if (pager) pager.style.display = data.totalPages > 1 ? 'inline-flex' : 'none';
                if (pageInd) pageInd.textContent = `Halaman ${data.page} / ${data.totalPages}`;

                if (data.pdfDoc) {
                    wrap.innerHTML = `<div class="p-3 text-center bg-light"><canvas id="customPdfCanvas" style="max-width:100%; border:1px solid #CBD5E1; border-radius:8px; background:#fff;"></canvas></div>`;
                    data.pdfDoc.getPage(data.page).then(page => {
                        const viewport = page.getViewport({ scale: 1.35 });
                        const canvas = document.getElementById('customPdfCanvas');
                        if (!canvas) return;
                        canvas.height = viewport.height;
                        canvas.width = viewport.width;
                        page.render({ canvasContext: canvas.getContext('2d'), viewport });
                    });
                } else {
                    wrap.innerHTML = `<div class="p-3"><iframe src="${data.blobUrl}#page=${data.page}" style="width:100%; height:520px; border:1px solid #E2E8F0; border-radius:8px;"></iframe></div>`;
                }
                return;
            }

            if (data.kind === 'ppt') {
                cntBadge.textContent = `${data.totalPages} slide`;
                if (pager) pager.style.display = data.totalPages > 1 ? 'inline-flex' : 'none';
                if (pageInd) pageInd.textContent = `Slide ${data.page} / ${data.totalPages}`;
                const slide = data.slides[data.page - 1] || { title: `Slide ${data.page}`, lines: [] };
                wrap.innerHTML = `
                    <div class="p-4 bg-light">
                        <div class="bg-white border rounded-3 p-4 mx-auto shadow-sm" style="max-width: 820px; min-height: 300px;">
                            <div class="d-flex justify-content-between align-items-center border-bottom pb-2 mb-3">
                                <span class="badge bg-dark">Slide ${data.page} dari ${data.totalPages}</span>
                                <span class="text-muted small">${data.fileName}</span>
                            </div>
                            <h6 class="fw-bold text-dark mb-3">${slide.title || 'Slide ' + data.page}</h6>
                            ${slide.lines.length
                                ? `<ul class="mb-0 text-dark" style="font-size: 13px; line-height: 1.7;">${slide.lines.map(l => `<li>${l}</li>`).join('')}</ul>`
                                : `<p class="text-muted mb-0" style="font-size: 12.5px;">Slide berisi elemen visual / tanpa teks.</p>`}
                        </div>
                    </div>`;
                return;
            }

            // Excel / CSV (per-sheet + per-halaman)
            const sh = data.sheets[data.sheetIdx || 0];
            const start = ((data.page || 1) - 1) * EXCEL_PAGE_SIZE;
            const pageRows = sh.rows.slice(start, start + EXCEL_PAGE_SIZE);
            cntBadge.textContent = `${sh.rows.length} rows · ${data.totalPages} hal`;
            if (pager) pager.style.display = data.totalPages > 1 ? 'inline-flex' : 'none';
            if (pageInd) pageInd.textContent = `Halaman ${data.page} / ${data.totalPages}`;

            if (sheetTabs && data.sheets.length > 1) {
                sheetTabs.style.removeProperty('display');
                sheetTabs.innerHTML = data.sheets.map((s, idx) =>
                    `<button type="button" class="nav-pill-btn ${idx === (data.sheetIdx || 0) ? 'active' : ''}" style="padding: 4px 12px; font-size: 11.5px;" onclick="switchCustomExcelSheet(${idx})">${s.sheetName}</button>`
                ).join('');
            }

            wrap.innerHTML = `<table class="lines-table"><thead id="dynExHead"></thead><tbody id="dynExBody"></tbody></table>`;
            renderExcelPreviewTable(document.getElementById('dynExHead'), document.getElementById('dynExBody'), sh.headers, pageRows, start);
        }

        function clearCustomSupportFile() {
            delete customSupportPreviewMap[activeInputSupportName];
            const inp = document.getElementById('customSupportUpload');
            if (inp) inp.value = '';
            renderCustomSupportPreview(activeInputSupportName);
            showToast(`File ${activeInputSupportName} berhasil dihapus`);
        }

        function handleCustomSupportUpload(input) {
            if (!input.files || !input.files[0]) return;
            const file = input.files[0];
            const fileName = file.name;
            const ext = fileName.split('.').pop().toLowerCase();
            const targetName = activeInputSupportName;

            // 1. Gambar
            if (['png', 'jpg', 'jpeg', 'webp', 'gif'].includes(ext)) {
                const reader = new FileReader();
                reader.onload = ev => {
                    customSupportPreviewMap[targetName] = { fileName, kind: 'image', dataUrl: ev.target.result, page: 1, totalPages: 1 };
                    renderCustomSupportPreview(targetName);
                    showToast(`Gambar "${fileName}" berhasil di-attach`);
                };
                reader.readAsDataURL(file);
                input.value = '';
                return;
            }

            // 2. PDF (per halaman via PDF.js)
            if (ext === 'pdf') {
                const blobUrl = URL.createObjectURL(file);
                if (typeof pdfjsLib !== 'undefined') {
                    pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdn.jsdelivr.net/npm/pdfjs-dist@3.11.174/build/pdf.worker.min.js';
                    const reader = new FileReader();
                    reader.onload = ev => {
                        pdfjsLib.getDocument({ data: new Uint8Array(ev.target.result) }).promise.then(pdfDoc => {
                            customSupportPreviewMap[targetName] = { fileName, kind: 'pdf', pdfDoc, blobUrl, page: 1, totalPages: pdfDoc.numPages };
                            renderCustomSupportPreview(targetName);
                            showToast(`PDF "${fileName}" berhasil di-attach (${pdfDoc.numPages} halaman)`);
                        }).catch(() => {
                            customSupportPreviewMap[targetName] = { fileName, kind: 'pdf', pdfDoc: null, blobUrl, page: 1, totalPages: 1 };
                            renderCustomSupportPreview(targetName);
                        });
                    };
                    reader.readAsArrayBuffer(file);
                } else {
                    customSupportPreviewMap[targetName] = { fileName, kind: 'pdf', pdfDoc: null, blobUrl, page: 1, totalPages: 1 };
                    renderCustomSupportPreview(targetName);
                }
                input.value = '';
                return;
            }

            // 3. PPT / PPTX (per slide via JSZip)
            if (ext === 'pptx' || ext === 'ppt') {
                if (ext === 'pptx' && typeof JSZip !== 'undefined') {
                    const reader = new FileReader();
                    reader.onload = ev => {
                        JSZip.loadAsync(ev.target.result).then(async zip => {
                            const slideKeys = Object.keys(zip.files)
                                .filter(k => /^ppt\/slides\/slide\d+\.xml$/i.test(k))
                                .sort((a, b) => Number(a.match(/\d+/)[0]) - Number(b.match(/\d+/)[0]));
                            const slides = [];
                            for (const key of slideKeys) {
                                const xmlText = await zip.files[key].async('text');
                                const doc = new DOMParser().parseFromString(xmlText, 'application/xml');
                                const texts = Array.from(doc.getElementsByTagName('a:t')).map(n => n.textContent.trim()).filter(Boolean);
                                slides.push({ title: texts[0] || `Slide ${slides.length + 1}`, lines: texts.slice(1) });
                            }
                            if (!slides.length) slides.push({ title: fileName, lines: ['Presentasi PowerPoint siap dilampirkan.'] });
                            customSupportPreviewMap[targetName] = { fileName, kind: 'ppt', slides, page: 1, totalPages: slides.length };
                            renderCustomSupportPreview(targetName);
                            showToast(`PPT "${fileName}" berhasil di-attach (${slides.length} slide)`);
                        });
                    };
                    reader.readAsArrayBuffer(file);
                } else {
                    customSupportPreviewMap[targetName] = {
                        fileName,
                        kind: 'ppt',
                        slides: [{ title: fileName, lines: ['Format .ppt biner terlampir (gunakan .pptx untuk preview teks per slide).'] }],
                        page: 1,
                        totalPages: 1
                    };
                    renderCustomSupportPreview(targetName);
                }
                input.value = '';
                return;
            }

            // 4. Excel / CSV (per sheet + per halaman)
            if (typeof XLSX === 'undefined') return;
            const reader = new FileReader();
            reader.onload = ev => {
                const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
                const sheets = wb.SheetNames.map(sheetName => {
                    const ws = wb.Sheets[sheetName];
                    const rawRows = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: '' })
                        .filter(r => r && r.some(c => String(c).trim() !== ''));
                    const headers = rawRows.length ? rawRows[0].map(h => String(h).trim()) : ['Data'];
                    const rows = rawRows.slice(1);
                    return { sheetName, headers, rows };
                });
                const firstRows = sheets[0] ? sheets[0].rows.length : 0;
                customSupportPreviewMap[targetName] = {
                    fileName,
                    kind: 'excel',
                    sheets,
                    sheetIdx: 0,
                    page: 1,
                    totalPages: Math.max(1, Math.ceil(firstRows / EXCEL_PAGE_SIZE))
                };
                renderCustomSupportPreview(targetName);
                showToast(`Excel "${fileName}" berhasil di-attach (${sheets.length} sheet)`);
                input.value = '';
            };
            reader.readAsArrayBuffer(file);
        }

        function setInputHcMode(mode) {
            hcMode = mode;
            document.getElementById('inBtnViewMode').classList.toggle('active', mode === 'view');
            document.getElementById('inBtnEditMode').classList.toggle('active', mode === 'edit');
            const label = mode === 'edit' ? 'Edit Mode' : 'View Mode';
            document.getElementById('hcModeBadge').textContent = label;
            const customBadge = document.getElementById('customModeBadge');
            if (customBadge) customBadge.textContent = label;
            renderHcTable();
            renderTelcoTable();
            renderWabaTable();
        }

        const TELCO_COLS = ['account', 'date', 'time', 'ani', 'ext', 'destination', 'duration', 'amount'];
        let telcoRows = [
            { account: 'TCID-IN', date: '2026-09-01', time: '13:20:58', ani: '628041300300', ext: '460034', destination: '085267513636', duration: 143, amount: 2376 }
        ];

        function renderTelcoTable() {
            const tbody = document.getElementById('telcoTableBody');
            const tfoot = document.getElementById('telcoTableFoot');
            if (!tbody) return;
            let totalDur = 0;
            let totalAmt = 0;

            tbody.innerHTML = telcoRows.map((r, i) => {
                totalDur += Number(r.duration) || 0;
                totalAmt += Number(r.amount) || 0;
                return `
                    <tr>
                        <td class="excel-rownum">${i + 1}</td>
                        <td><input type="text" class="excel-cell-input" value="${String(r.account ?? '').replace(/"/g, '&quot;')}" oninput="telcoRows[${i}].account=this.value; renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 0)"></td>
                        <td><input type="text" class="excel-cell-input" value="${String(r.date ?? '').replace(/"/g, '&quot;')}" placeholder="YYYY-MM-DD" oninput="telcoRows[${i}].date=this.value; renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 1)"></td>
                        <td><input type="text" class="excel-cell-input" value="${String(r.time ?? '').replace(/"/g, '&quot;')}" placeholder="HH:MM:SS" oninput="telcoRows[${i}].time=this.value; renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 2)"></td>
                        <td><input type="text" class="excel-cell-input font-monospace" value="${String(r.ani ?? '').replace(/"/g, '&quot;')}" oninput="telcoRows[${i}].ani=this.value; renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 3)"></td>
                        <td><input type="text" class="excel-cell-input font-monospace" value="${String(r.ext ?? '').replace(/"/g, '&quot;')}" oninput="telcoRows[${i}].ext=this.value; renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 4)"></td>
                        <td><input type="text" class="excel-cell-input font-monospace" value="${String(r.destination ?? '').replace(/"/g, '&quot;')}" oninput="telcoRows[${i}].destination=this.value; renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 5)"></td>
                        <td><input type="number" class="excel-cell-input num" value="${r.duration}" oninput="telcoRows[${i}].duration=Number(this.value)||0; updateTelcoTotals(); renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 6)"></td>
                        <td><input type="number" class="excel-cell-input num" value="${r.amount}" oninput="telcoRows[${i}].amount=Number(this.value)||0; updateTelcoTotals(); renderTelcoPreview()" onpaste="handleTelcoCellPaste(event, ${i}, 7)"></td>
                        <td class="text-center">
                            <button type="button" class="btn-preview text-danger border-0" style="height: 26px; padding: 0 6px; font-size: 11px; background: transparent;" onclick="deleteTelcoRow(${i})" title="Hapus baris">
                                <i class="bi bi-trash"></i>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            document.getElementById('telcoRowCountBadge').textContent = `${telcoRows.length} rows`;
            tfoot.innerHTML = `
                <tr>
                    <td colspan="7" class="text-end text-muted" style="font-size: 11px; letter-spacing: 0.5px;">TOTAL</td>
                    <td class="text-end fw-bold text-dark" id="telcoTotalDurCell">${fmtIdr(totalDur)}</td>
                    <td class="text-end fw-bold" style="color: #0F766E;" id="telcoTotalAmtCell">${fmtIdr(totalAmt)}</td>
                    <td></td>
                </tr>
            `;
            renderTelcoPreview();
        }

        function renderTelcoPreview() {
            const pBody = document.getElementById('telcoPreviewBody');
            const pFoot = document.getElementById('telcoPreviewFoot');
            const pBadge = document.getElementById('telcoPreviewCountBadge');
            if (!pBody) return;

            let totalDur = 0;
            let totalAmt = 0;
            pBody.innerHTML = telcoRows.map((r, i) => {
                const dur = Number(r.duration) || 0;
                const amt = Number(r.amount) || 0;
                totalDur += dur;
                totalAmt += amt;
                return `
                    <tr>
                        <td class="text-muted">${i + 1}</td>
                        <td class="fw-semibold text-dark">${r.account || '—'}</td>
                        <td>${r.date || '—'}</td>
                        <td>${r.time || '—'}</td>
                        <td class="font-monospace">${r.ani || '—'}</td>
                        <td class="font-monospace">${r.ext || '—'}</td>
                        <td class="font-monospace">${r.destination || '—'}</td>
                        <td class="td-num">${fmtIdr(dur)}</td>
                        <td class="td-actual">${fmtIdr(amt)}</td>
                    </tr>
                `;
            }).join('');

            if (pBadge) pBadge.textContent = `${telcoRows.length} rows`;
            if (pFoot) {
                pFoot.innerHTML = `
                    <tr>
                        <td colspan="7" class="text-end text-muted" style="font-size: 11px; letter-spacing: 0.5px;">TOTAL PREVIEW</td>
                        <td class="td-num">${fmtIdr(totalDur)}</td>
                        <td class="td-actual">${fmtIdr(totalAmt)}</td>
                    </tr>
                `;
            }
        }

        function updateTelcoTotals() {
            let totalDur = 0, totalAmt = 0;
            telcoRows.forEach(r => {
                totalDur += Number(r.duration) || 0;
                totalAmt += Number(r.amount) || 0;
            });
            const durEl = document.getElementById('telcoTotalDurCell');
            const amtEl = document.getElementById('telcoTotalAmtCell');
            if (durEl) durEl.textContent = fmtIdr(totalDur);
            if (amtEl) amtEl.textContent = fmtIdr(totalAmt);
        }

        function addTelcoRow() {
            telcoRows.push({ account: '', date: '', time: '', ani: '', ext: '', destination: '', duration: 0, amount: 0 });
            renderTelcoTable();
        }

        function deleteTelcoRow(idx) {
            telcoRows.splice(idx, 1);
            if (telcoRows.length === 0) {
                telcoRows.push({ account: '', date: '', time: '', ani: '', ext: '', destination: '', duration: 0, amount: 0 });
            }
            renderTelcoTable();
        }

        function handleTelcoCellPaste(e, startRow, startCol) {
            const text = (e.clipboardData || window.clipboardData).getData('text');
            if (!text || (!text.includes('\t') && !text.includes('\n'))) return;
            e.preventDefault();

            const lines = text.replace(/\r/g, '').split('\n').filter(l => l.trim() !== '');
            if (!lines.length) return;

            const firstCells = lines[0].split('\t').map(s => s.trim().toUpperCase());
            const startIdx = (firstCells[0] === 'ACCOUNT' && firstCells[1] === 'DATE') ? 1 : 0;

            let added = 0;
            for (let i = startIdx; i < lines.length; i++) {
                const targetRow = startRow + (i - startIdx);
                while (telcoRows.length <= targetRow) {
                    telcoRows.push({ account: '', date: '', time: '', ani: '', ext: '', destination: '', duration: 0, amount: 0 });
                }
                const cells = lines[i].split('\t');
                cells.forEach((val, cOffset) => {
                    const colIdx = startCol + cOffset;
                    if (colIdx < TELCO_COLS.length) {
                        const key = TELCO_COLS[colIdx];
                        const clean = val.trim();
                        telcoRows[targetRow][key] = (key === 'duration' || key === 'amount')
                            ? (Number(clean.replace(/[^0-9.-]/g, '')) || 0)
                            : clean;
                    }
                });
                added++;
            }
            renderTelcoTable();
            showToast(`${added} baris dari Excel berhasil di-paste ke tabel Telco`);
        }

        function importTelcoExcel(input) {
            if (!input.files || !input.files[0]) return;
            const file = input.files[0];
            if (typeof XLSX === 'undefined') {
                showToast('Library Excel belum termuat, coba gunakan Paste dari Excel');
                return;
            }
            const reader = new FileReader();
            reader.onload = function(ev) {
                const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
                const ws = wb.Sheets[wb.SheetNames[0]];
                const rows = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: '' });
                const parsed = [];
                rows.forEach(cols => {
                    if (!cols || cols.every(c => String(c).trim() === '')) return;
                    const c0 = String(cols[0] || '').trim().toUpperCase();
                    if (c0 === 'ACCOUNT') return;
                    parsed.push({
                        account: String(cols[0] || '').trim(),
                        date: String(cols[1] || '').trim(),
                        time: String(cols[2] || '').trim(),
                        ani: String(cols[3] || '').trim(),
                        ext: String(cols[4] || '').trim(),
                        destination: String(cols[5] || '').trim(),
                        duration: Number(String(cols[6] || '0').replace(/[^0-9.-]/g, '')) || 0,
                        amount: Number(String(cols[7] || '0').replace(/[^0-9.-]/g, '')) || 0
                    });
                });
                if (parsed.length) {
                    telcoRows = parsed;
                    renderTelcoTable();
                    showToast(`${parsed.length} baris dari "${file.name}" berhasil di-import`);
                } else {
                    showToast('Tidak ditemukan baris data yang valid pada file Excel');
                }
                input.value = '';
            };
            reader.readAsArrayBuffer(file);
        }

        let wabaQuoteRows = [
            { item: 'Setup & Integration WABA TransCXP with Scheduler system PGI (5 Mandays)', category: 'manual', categorySource: 'manual', unitPrice: 7500000, qty: 1, rawCount: 1, detectedMin: 0, isAuto: false },
            { item: 'Discount', category: 'manual', categorySource: 'manual', unitPrice: -1000000, qty: 1, rawCount: 1, detectedMin: 0, isAuto: false },
            { item: 'Monthly Dedicated Server cost', category: 'manual', categorySource: 'manual', unitPrice: 1750000, qty: 1, rawCount: 1, detectedMin: 0, isAuto: false },
            { item: 'WhatsApp - Marketing / delivered message (minimum 1000 traffic)', category: 'marketing', categorySource: 'auto', unitPrice: 800, qty: 1000, rawCount: 2, detectedMin: 1000, isAuto: true },
            { item: 'WhatsApp Utility / delivered message (minimum 1000 traffic)', category: 'utility', categorySource: 'auto', unitPrice: 500, qty: 1000, rawCount: 1, detectedMin: 1000, isAuto: true },
            { item: 'WhatsApp Authentication / delivered message', category: 'authentication', categorySource: 'auto', unitPrice: 500, qty: 1, rawCount: 1, detectedMin: 0, isAuto: true },
            { item: 'WhatsApp Service Inbound (minimum 1000 traffic)', category: 'service', categorySource: 'auto', unitPrice: 50, qty: 1000, rawCount: 2, detectedMin: 1000, isAuto: true }
        ];

        let activeWabaSheet = 'OUTBOUND';
        let wabaSheets = {
            OUTBOUND: {
                headers: ['Broadcast Name', 'Template Name', 'Category', 'Sender Phone Number', 'Recipient Number', 'Language', 'Status', 'Sent At', 'Delivered At', 'Error Message'],
                rows: [
                    ['2026-09-30 ivr', 'ivr', 'MARKETING', '+62 811-1660-770', '6281227191227', 'id', 'read', '2026-09-30 15:53:44', '2026-09-30 08:53:49', '-'],
                    ['2026-09-30 st_satu_wm_new', 'st_satu_wm_new', 'MARKETING', '+62 811-1660-770', '6282210142545', 'id', 'delivered', '2026-09-30 14:01:13', '2026-09-30 07:11:44', '-'],
                    ['2026-09-30 otp_template_ind', 'otp_template_ind', 'AUTHENTICATION', '+62 811-1660-770', '6287885248394', 'id', 'delivered', '2026-09-30 06:47:35', '2026-09-29 23:47:36', '-'],
                    ['2026-09-30 utility_confirm', 'utility_confirm', 'UTILITY', '+62 811-1660-770', '6281361223396', 'id', 'read', '2026-09-30 10:15:00', '2026-09-30 10:15:04', '-']
                ]
            },
            INBOUND: {
                headers: ['Customer Name', 'Recipient Name', 'Event Type', 'Status', 'Meta Timestamp', 'Message', 'Billing Session ID', 'Error Code', 'Error Message'],
                rows: [
                    ['rofelino rozano', '628112227763', 'inbound', 'received', '2026-09-30 18:18:46', 'Ya, rincian benar', 'c3389bc2-5c5d-423b-8804-40e620ea2d91', '', '-'],
                    ['ura', '6288980444172', 'inbound', 'received', '2026-09-30 18:42:09', 'Image', '18f11186-8a89-45f9-a33f-f75ea26eea19', '', '-']
                ]
            }
        };

        // Helper kompatibilitas untuk buildIntegratedRevenueLines
        const wabaRawRows = { get length() { return (wabaSheets.OUTBOUND?.rows.length || 0) + (wabaSheets.INBOUND?.rows.length || 0); } };

        const WABA_CATEGORY_OPTIONS = [
            { value: 'manual', label: 'Manual' },
            { value: 'marketing', label: 'Marketing' },
            { value: 'utility', label: 'Utility' },
            { value: 'authentication', label: 'Authentication' },
            { value: 'service', label: 'Service / Inbound' }
        ];

        function isSkippableWabaSheet(name) {
            return /pivot|summary|rekap|total/i.test(String(name || ''));
        }

        function resolveWabaSheet(targetType) {
            if (wabaSheets[targetType]) return wabaSheets[targetType];
            const keys = Object.keys(wabaSheets).filter(k => !isSkippableWabaSheet(k));
            for (const k of keys) {
                const hdrs = (wabaSheets[k].headers || []).map(h => String(h || '').trim().toLowerCase());
                if (targetType === 'OUTBOUND' && (hdrs.includes('category') || hdrs.includes('broadcast name') || hdrs.includes('template name'))) {
                    return wabaSheets[k];
                }
                if (targetType === 'INBOUND' && (hdrs.includes('event type') || hdrs.includes('billing session id'))) {
                    return wabaSheets[k];
                }
            }
            return null;
        }

        function detectWabaCategoryFromText(itemText) {
            const t = String(itemText || '').toLowerCase();
            if (t.includes('marketing')) return 'marketing';
            if (t.includes('utility')) return 'utility';
            if (t.includes('authentication') || t.includes('auth')) return 'authentication';
            if (t.includes('inbound') || t.includes('service')) return 'service';
            return '';
        }

        function detectWabaMinQtyFromText(itemText) {
            const m = String(itemText || '').match(/\bmin(?:imum)?\s*([\d.,]+)/i);
            if (!m) return 0;
            const num = Number(m[1].replace(/[.,]/g, ''));
            return isNaN(num) ? 0 : num;
        }

        function getWabaDynamicCategories(includeTc) {
            const opts = [...WABA_CATEGORY_OPTIONS];
            const stdKeys = new Set(['marketing', 'utility', 'authentication', 'service', 'inbound']);
            const discovered = new Set();
            Object.keys(wabaSheets).filter(k => !isSkippableWabaSheet(k)).forEach(k => {
                const sh = wabaSheets[k];
                const hdrs = (sh.headers || []).map(h => String(h || '').trim().toLowerCase());
                const catIdx = hdrs.indexOf('category');
                if (catIdx < 0) return;
                (sh.rows || []).forEach(r => {
                    const rawVal = String(r[catIdx] || '').trim();
                    if (!rawVal || rawVal === '-') return;
                    const low = rawVal.toLowerCase();
                    if (!stdKeys.has(low) && !discovered.has(low)) {
                        discovered.add(low);
                        opts.push({ value: `raw:${rawVal.toUpperCase()}`, label: `${rawVal} (Excel)` });
                    }
                });
            });
            if (includeTc) opts.push({ value: 't&c', label: 'T&C' });
            return opts;
        }

        function evaluateWabaCategory(cat) {
            if (!cat || cat === 'manual' || cat === 't&c') return null;

            // Tahap 1: Kategori dinamis hasil scan dari kolom Category di file Excel
            if (String(cat).startsWith('raw:')) {
                const targetVal = cat.slice(4).toUpperCase();
                let count = 0;
                Object.keys(wabaSheets).filter(k => !isSkippableWabaSheet(k)).forEach(k => {
                    const sh = wabaSheets[k];
                    const hdrs = (sh.headers || []).map(h => String(h || '').trim().toLowerCase());
                    const colIdx = hdrs.indexOf('category');
                    if (colIdx < 0) return;
                    const statusIdx = hdrs.indexOf('status');
                    (sh.rows || []).forEach(row => {
                        if (String(row[colIdx] || '').trim().toUpperCase() !== targetVal) return;
                        if (statusIdx >= 0) {
                            const st = String(row[statusIdx] || '').trim().toLowerCase();
                            if (st === 'failed' || st === 'error') return;
                        }
                        count++;
                    });
                });
                return count;
            }

            // Tahap 2: Service / Inbound (cek sheet INBOUND dulu, fallback ke 1-sheet Category=SERVICE)
            if (cat === 'service') {
                const inbSh = resolveWabaSheet('INBOUND');
                if (inbSh) {
                    const statusIdx = inbSh.headers.findIndex(h => String(h || '').trim().toLowerCase() === 'status');
                    if (statusIdx >= 0) {
                        let count = 0;
                        inbSh.rows.forEach(row => {
                            if (String(row[statusIdx] || '').trim().toUpperCase() === 'RECEIVED') count++;
                        });
                        return count;
                    }
                    return inbSh.rows.length;
                }
                // Fallback 1-file / non-INBOUND-OUTBOUND: cek kolom Category = SERVICE atau Direction/Type = INBOUND
                const keys = Object.keys(wabaSheets).filter(k => !isSkippableWabaSheet(k));
                for (const k of keys) {
                    const sh = wabaSheets[k];
                    const hdrs = (sh.headers || []).map(h => String(h || '').trim().toLowerCase());
                    const catIdx = hdrs.indexOf('category');
                    const dirIdx = hdrs.findIndex(h => h === 'direction' || h === 'event type');
                    const statusIdx = hdrs.indexOf('status');
                    if (catIdx >= 0 || dirIdx >= 0) {
                        let count = 0;
                        sh.rows.forEach(row => {
                            const cVal = catIdx >= 0 ? String(row[catIdx] || '').trim().toUpperCase() : '';
                            const dVal = dirIdx >= 0 ? String(row[dirIdx] || '').trim().toUpperCase() : '';
                            if (cVal !== 'SERVICE' && dVal !== 'INBOUND') return;
                            if (statusIdx >= 0) {
                                const st = String(row[statusIdx] || '').trim().toLowerCase();
                                if (st === 'failed' || st === 'error') return;
                            }
                            count++;
                        });
                        return count;
                    }
                }
                return 0;
            }

            // Marketing / Utility / Authentication
            const targetVal = cat.toUpperCase();
            const outSh = resolveWabaSheet('OUTBOUND');
            if (!outSh) return 0;
            const colIdx = outSh.headers.findIndex(h => String(h || '').trim().toLowerCase() === 'category');
            if (colIdx < 0) return 0;
            const statusIdx = outSh.headers.findIndex(h => String(h || '').trim().toLowerCase() === 'status');
            let count = 0;
            outSh.rows.forEach(row => {
                const cellVal = String(row[colIdx] || '').trim().toUpperCase();
                if (cellVal !== targetVal) return;
                if (statusIdx >= 0) {
                    const st = String(row[statusIdx] || '').trim().toLowerCase();
                    if (st && st !== 'delivered' && st !== 'read') return;
                }
                count++;
            });
            return count;
        }

        function syncWabaQtyFromRaw() {
            wabaQuoteRows.forEach(q => {
                if (q.categorySource !== 'manual') {
                    const autoCat = detectWabaCategoryFromText(q.item);
                    if (autoCat) {
                        q.category = autoCat;
                        q.categorySource = 'auto';
                    } else {
                        q.category = q.category || 'manual';
                        q.categorySource = 'manual';
                    }
                }

                const minQ = q.detectedMin > 0 ? q.detectedMin : detectWabaMinQtyFromText(q.item);
                q.detectedMin = minQ;
                if (q.category && q.category !== 'manual') {
                    q.isAuto = true;
                    const res = evaluateWabaCategory(q.category);
                    q.rawCount = res !== null ? res : 0;
                    q.qty = minQ > 0 ? Math.max(minQ, q.rawCount) : q.rawCount;
                } else {
                    q.isAuto = false;
                    if (minQ > 0 && (Number(q.qty) || 0) < minQ) q.qty = minQ;
                }
            });
        }

        function updateWabaQuoteCategory(idx, val) {
            if (!wabaQuoteRows[idx]) return;
            wabaQuoteRows[idx].category = val || 'manual';
            wabaQuoteRows[idx].categorySource = 'manual';
            syncWabaQtyFromRaw();
            renderWabaQuoteTable();
        }

        function switchWabaSheet(sheetName) {
            activeWabaSheet = sheetName;
            renderWabaRawTable();
        }

        function renderWabaTable() {
            syncWabaQtyFromRaw();
            renderWabaQuoteTable();
            renderWabaRawTable();
        }

        function renderWabaQuoteTable() {
            const tbody = document.getElementById('wabaQuoteBody');
            const tfoot = document.getElementById('wabaQuoteFoot');
            if (!tbody) return;

            let grandTotal = 0;
            tbody.innerHTML = wabaQuoteRows.map((r, i) => {
                const amt = (Number(r.unitPrice) || 0) * (Number(r.qty) || 0);
                grandTotal += amt;
                const amtColor = amt < 0 ? '#DC2626' : '#0F766E';
                const minQ = Number(r.detectedMin) || 0;
                const isMinApplied = minQ > 0 && (Number(r.rawCount) || 0) < minQ;
                const qtyHintHtml = (r.isAuto && isMinApplied)
                    ? `Raw: ${fmtIdr(r.rawCount || 0)} &rarr; Min ${fmtIdr(minQ)}`
                    : '';
                const curCat = r.category || 'manual';
                return `
                    <tr>
                        <td class="excel-rownum">${i + 1}</td>
                        <td><input type="text" class="excel-cell-input fw-semibold" style="min-width:340px;" value="${String(r.item || '').replace(/"/g, '&quot;')}" placeholder="Nama item quotation (tulis 'minimum 1000' jika ada min. traffic)..." oninput="wabaQuoteRows[${i}].item=this.value" onchange="syncWabaQtyFromRaw(); renderWabaQuoteTable();"></td>
                        <td><input type="number" step="any" class="excel-cell-input num" value="${r.unitPrice}" oninput="wabaQuoteRows[${i}].unitPrice=Number(this.value)||0; updateWabaQuoteTotals(${i})"></td>
                        <td>
                            <input type="number" step="any" class="excel-cell-input num" id="wabaQtyInput_${i}" value="${r.qty}" oninput="wabaQuoteRows[${i}].qty=Number(this.value)||0; updateWabaQuoteTotals(${i})">
                            <div id="wabaQtyHint_${i}" style="font-size: 9.5px; color: #B45309; padding: 0 6px 2px; text-align: right; line-height: 1.1; display: ${qtyHintHtml ? 'block' : 'none'};">${qtyHintHtml}</div>
                        </td>
                        <td class="text-end px-2 fw-bold" style="color:${amtColor};" id="wabaQuoteAmt_${i}">${fmtIdr(amt)}</td>
                        <td class="text-center">
                            <button type="button" class="btn-preview text-danger border-0" style="height:26px; padding:0 6px; font-size:11px; background:transparent;" onclick="deleteWabaQuoteRow(${i})" title="Hapus item">
                                <i class="bi bi-trash"></i>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            document.getElementById('wabaQuoteCountBadge').textContent = `${wabaQuoteRows.length} items`;
            tfoot.innerHTML = `
                <tr>
                    <td colspan="4" class="text-end text-muted" style="font-size:11px; letter-spacing:0.5px;">TOTAL WABA (IDR)</td>
                    <td class="text-end fw-bold" style="color:#0F766E;" id="wabaQuoteGrandCell">Rp ${fmtIdr(grandTotal)}</td>
                    <td></td>
                </tr>
            `;
        }

        function updateWabaQuoteTotals(idx) {
            const r = wabaQuoteRows[idx];
            if (r) {
                const amt = (Number(r.unitPrice) || 0) * (Number(r.qty) || 0);
                const cell = document.getElementById(`wabaQuoteAmt_${idx}`);
                if (cell) {
                    cell.textContent = fmtIdr(amt);
                    cell.style.color = amt < 0 ? '#DC2626' : '#0F766E';
                }
            }
            const grand = wabaQuoteRows.reduce((s, x) => s + ((Number(x.unitPrice) || 0) * (Number(x.qty) || 0)), 0);
            const gEl = document.getElementById('wabaQuoteGrandCell');
            if (gEl) gEl.textContent = 'Rp ' + fmtIdr(grand);
        }

        function addWabaQuoteRow() {
            wabaQuoteRows.push({ item: '', category: 'manual', categorySource: 'manual', unitPrice: 0, qty: 1, rawCount: 0, detectedMin: 0, isAuto: false });
            renderWabaQuoteTable();
        }

        function deleteWabaQuoteRow(idx) {
            wabaQuoteRows.splice(idx, 1);
            if (!wabaQuoteRows.length) addWabaQuoteRow();
            else renderWabaQuoteTable();
        }

        function renderWabaRawTable() {
            const tabsEl = document.getElementById('wabaSheetTabs');
            const headEl = document.getElementById('wabaRawHead');
            const tbody = document.getElementById('wabaRawBody');
            if (!tbody || !headEl) return;

            const sheetNames = Object.keys(wabaSheets);
            if (!wabaSheets[activeWabaSheet] && sheetNames.length) activeWabaSheet = sheetNames[0];
            const sh = wabaSheets[activeWabaSheet] || { headers: [], rows: [] };

            if (tabsEl) {
                tabsEl.innerHTML = sheetNames.map(sn => {
                    const cnt = wabaSheets[sn].rows.length;
                    const act = sn === activeWabaSheet ? 'active' : '';
                    return `<button type="button" class="nav-pill-btn ${act}" style="padding: 4px 12px; font-size: 11.5px;" onclick="switchWabaSheet('${sn.replace(/'/g, "\\'")}')">${sn} <span class="tab-badge">${cnt}</span></button>`;
                }).join('');
            }

            headEl.innerHTML = `<tr><th style="width:46px;">No</th>${sh.headers.map(h => `<th>${h}</th>`).join('')}<th style="width:46px;">Aksi</th></tr>`;

            const displayLimit = 100;
            const visibleRows = sh.rows.slice(0, displayLimit);
            tbody.innerHTML = visibleRows.map((r, i) => `
                <tr>
                    <td class="excel-rownum">${i + 1}</td>
                    ${sh.headers.map((_, ci) => `
                        <td><input type="text" class="excel-cell-input" style="min-width:110px;" value="${String(r[ci] ?? '').replace(/"/g, '&quot;')}" oninput="wabaSheets['${activeWabaSheet}'].rows[${i}][${ci}]=this.value; syncWabaQtyFromRaw(); renderWabaQuoteTable();" onpaste="handleWabaRawPaste(event, ${i}, ${ci})"></td>
                    `).join('')}
                    <td class="text-center">
                        <button type="button" class="btn-preview text-danger border-0" style="height:26px; padding:0 6px; font-size:11px; background:transparent;" onclick="deleteWabaRawRow(${i})" title="Hapus baris">
                            <i class="bi bi-trash"></i>
                        </button>
                    </td>
                </tr>
            `).join('') + (sh.rows.length > displayLimit ? `<tr><td colspan="${sh.headers.length + 2}" class="text-center text-muted py-2 small">Menampilkan ${displayLimit} dari ${sh.rows.length} baris (seluruh ${sh.rows.length} baris tetap dihitung otomatis ke Qty Quotation).</td></tr>` : '');

            document.getElementById('wabaRawCountBadge').textContent = `${sh.rows.length} rows (${activeWabaSheet})`;
        }

        function addWabaRawRow() {
            const sh = wabaSheets[activeWabaSheet];
            if (!sh) return;
            sh.rows.push(sh.headers.map(() => ''));
            syncWabaQtyFromRaw();
            renderWabaTable();
        }

        function deleteWabaRawRow(idx) {
            const sh = wabaSheets[activeWabaSheet];
            if (!sh) return;
            sh.rows.splice(idx, 1);
            syncWabaQtyFromRaw();
            renderWabaTable();
        }

        function clearWabaRawRows() {
            if (wabaSheets[activeWabaSheet]) wabaSheets[activeWabaSheet].rows = [];
            syncWabaQtyFromRaw();
            renderWabaTable();
            showToast(`Raw data sheet ${activeWabaSheet} dikosongkan`);
        }

        function handleWabaRawPaste(e, startRow, startCol) {
            const text = (e.clipboardData || window.clipboardData).getData('text');
            if (!text || (!text.includes('\t') && !text.includes('\n'))) return;
            e.preventDefault();
            const sh = wabaSheets[activeWabaSheet];
            if (!sh) return;
            const lines = text.replace(/\r/g, '').split('\n').filter(l => l.trim() !== '');
            if (!lines.length) return;

            for (let i = 0; i < lines.length; i++) {
                const tr = startRow + i;
                while (sh.rows.length <= tr) sh.rows.push(sh.headers.map(() => ''));
                lines[i].split('\t').forEach((val, cOff) => {
                    const tc = startCol + cOff;
                    if (tc < sh.headers.length) sh.rows[tr][tc] = val.trim();
                });
            }
            syncWabaQtyFromRaw();
            renderWabaTable();
            showToast(`Raw data ${activeWabaSheet} di-paste & Qty Quotation otomatis terupdate`);
        }

        function importWabaRawExcel(input) {
            if (!input.files || !input.files[0]) return;
            const file = input.files[0];
            if (typeof XLSX === 'undefined') return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
                const newSheets = {};
                wb.SheetNames.forEach(sName => {
                    const ws = wb.Sheets[sName];
                    const raw = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: '' })
                        .filter(r => r && r.some(c => String(c).trim() !== ''));
                    if (!raw.length) return;
                    // Ambil hanya kolom data mentah (lewati kolom kosong di awal jika ada, hentikan sebelum Pivot Table)
                    const headerRow = raw[0];
                    let rawColStart = headerRow.findIndex(h => String(h || '').trim() !== '');
                    if (rawColStart < 0) rawColStart = 0;
                    let rawColEnd = headerRow.findIndex((h, idx) => idx > rawColStart && (String(h || '').trim() === '' || /^row labels$/i.test(String(h || '').trim())));
                    if (rawColEnd < 0) rawColEnd = headerRow.length;
                    const headers = headerRow.slice(rawColStart, rawColEnd).map(h => String(h).trim());
                    const rows = raw.slice(1).map(r => headers.map((_, ci) => String(r[rawColStart + ci] ?? '').trim()));
                    newSheets[sName.toUpperCase()] = { headers, rows };
                });

                if (Object.keys(newSheets).length) {
                    wabaSheets = newSheets;
                    activeWabaSheet = Object.keys(newSheets)[0];
                    syncWabaQtyFromRaw();
                    renderWabaTable();
                    if (typeof renderLogicMasterTable === 'function') renderLogicMasterTable();
                    if (typeof renderRevenueTable === 'function') renderRevenueTable();
                    showToast(`File "${file.name}" (${Object.keys(newSheets).join(', ')}) di-import & Qty dihitung langsung dari Raw Data (tanpa Pivot)`);
                }
                input.value = '';
            };
            reader.readAsArrayBuffer(file);
        }

        function syncPeriodFromInput() {
            state.year = document.getElementById('inYearSelect').value;
            state.month = document.getElementById('inMonthSelect').value;
            document.getElementById('revYearSelect').value = state.year;
            document.getElementById('revMonthSelect').value = state.month;
            showToast(`Periode diubah ke ${state.month} ${state.year}`);
        }

        function updateHcCell(gIdx, rIdx, field, val) {
            HC_GROUPS[gIdx].rows[rIdx][field] = val;
            renderHcTable();
        }

        function renderHcTable() {
            const tbody = document.getElementById('hcTableBody');
            const tfoot = document.getElementById('hcTableFoot');
            let grandRate = 0;
            let grandPrice = 0;
            let totalStaff = 0;
            let html = '';

            HC_GROUPS.forEach((grp, gIdx) => {
                let grpRate = 0;
                let grpPrice = 0;

                grp.rows.forEach((r, rIdx) => {
                    totalStaff++;
                    const rate = Math.round((r.workingDays / 30) * 100) / 100;
                    const countingPrice = rate * r.unitPrice;
                    grpRate += rate;
                    grpPrice += countingPrice;

                    const statusBadge = `<span class="status-badge status-approved">${r.status}</span>`;
                    const remarksCell = hcMode === 'edit'
                        ? `<input type="text" class="tbl-inline-text" value="${r.remarks}" placeholder="Remarks..." onchange="updateHcCell(${gIdx}, ${rIdx}, 'remarks', this.value)">`
                        : (r.remarks ? `<span class="text-warning fw-semibold">${r.remarks}</span>` : '<span class="td-muted">—</span>');

                    const wdCell = hcMode === 'edit'
                        ? `<input type="number" class="tbl-inline-input" style="width:62px" min="0" max="31" value="${r.workingDays}" onchange="updateHcCell(${gIdx}, ${rIdx}, 'workingDays', Number(this.value))">`
                        : r.workingDays;

                    const billableCell = `<input type="checkbox" class="form-check-input" style="cursor: pointer; width: 16px; height: 16px; margin: 0;" ${r.billable ? 'checked' : ''} onchange="updateHcCell(${gIdx}, ${rIdx}, 'billable', this.checked ? 1 : 0)">`;

                    const nonBillableCell = `<input type="checkbox" class="form-check-input" style="cursor: pointer; width: 16px; height: 16px; margin: 0;" ${r.nonBillable ? 'checked' : ''} onchange="updateHcCell(${gIdx}, ${rIdx}, 'nonBillable', this.checked ? 1 : 0)">`;

                    html += `
                        <tr>
                            <td class="text-muted">${r.no}</td>
                            <td class="font-monospace fw-semibold">${r.nik}</td>
                            <td class="fw-semibold text-dark">${r.name}</td>
                            <td>${r.position}</td>
                            <td>${r.language}</td>
                            <td>${r.channel}</td>
                            <td>${statusBadge}</td>
                            <td>${r.joinDate}</td>
                            <td class="${r.lastDay ? 'text-danger fw-semibold' : 'td-muted'}">${r.lastDay || '—'}</td>
                            <td class="td-num">${wdCell}</td>
                            <td class="td-forecast">${rate}</td>
                            <td class="td-num">${fmtIdr(r.unitPrice)}</td>
                            <td class="td-actual">${fmtDecimalId(countingPrice)}</td>
                            <td class="text-center">${billableCell}</td>
                            <td>${remarksCell}</td>
                        </tr>
                    `;
                });

                grandRate += grpRate;
                grandPrice += grpPrice;

                html += `
                    <tr style="background: #F1F5F9; font-weight: 700;">
                        <td colspan="10" class="text-dark">${grp.subtotalLabel}</td>
                        <td class="td-forecast">${Math.round(grpRate * 100) / 100}</td>
                        <td></td>
                        <td class="td-actual">${fmtDecimalId(grpPrice)}</td>
                        <td colspan="2"></td>
                    </tr>
                `;
            });

            tbody.innerHTML = html;
            tfoot.innerHTML = `
                <tr>
                    <td colspan="10" class="text-end text-muted" style="font-size: 11px; letter-spacing: 0.5px;">GRAND TOTAL</td>
                    <td class="td-forecast">${Math.round(grandRate * 100) / 100}</td>
                    <td></td>
                    <td class="td-actual">${fmtDecimalId(grandPrice)}</td>
                    <td colspan="2"></td>
                </tr>
            `;
            document.getElementById('hcStaffCount').textContent = `${totalStaff} staff`;
        }

        /* =========================================================
           LIBRARY BAK TAB (NAMA PROJECT + FORM + LIST DATA)
        ========================================================= */
        let libFormMode = 'view';
        let libEditingIdx = -1;
        let libFormState = {
            projectName: '[031102] Panasonic — Inhealth Tower',
            customerLegalName: '',
            customerAddress: '',
            workDescription: '',
            poNumber: '',
            ppnPercent: '11',
            custPrintName: '',
            custTitle: '',
            subPrintName: '',
            subTitle: ''
        };

        let libSavedList = [
            {
                projectName: '[031102] Panasonic',
                customerLegalName: 'PT. PANASONIC GOBEL INDONESIA',
                customerAddress: 'Jl. Dewi Sartika No.14 RT.003 RW.012, Cawang, Kramat Jati, Jakarta Timur. DKI Jakarta 13630',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Rubiyono',
                custTitle: 'General Manager',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031104] Asus',
                customerLegalName: 'ASUS GLOBAL PTE. LTD',
                customerAddress: '15A Changi Business Park Central 1, 486035 Singapore',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Jonathan Hong',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031104] Asus',
                customerLegalName: 'ASUS TECHNOLOGY INDONESIA JAKARTA',
                customerAddress: 'THE KENSINGTON OFFICE TOWER, LT. 16, JL. BOULEVARD RAYA NO.1 RT. 001 RW. 002, KELAPA GADING TIMUR, KELAPA GADING, KOTA ADM. JAKARTA UTARA, DKI JAKARTA',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Jonathan Hong',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031105] Philips Call Center',
                customerLegalName: 'PT. PHILIPS INDONESIA COMMERCIAL',
                customerAddress: 'Gd. Cibis Nine Lt.10, Jl. TB. Simatupang No.2 RT. 001 RW.005 \nCilandak Timur, Pasar Minggu, Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Condrojoko Wijiasto',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031201] Danone Aqua Menyapa',
                customerLegalName: 'PT. TIRTA INVESTAMA',
                customerAddress: 'Gedung RDTX Place Lt. 5-9, Jl. Prof Dr. Satrio Kav 3, Blok X-5,\nKaret Kuningan, Setiabudi, Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Adistia Anjar Kusuma; Arrum Kartikawati; Kathy Rizfamurti; Riza Rahman',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031112] Danone Telepharma',
                customerLegalName: 'PT. SARIHUSADA GENERASI MAHARDHIKA',
                customerAddress: 'Jl. Kusumanegara 173 Kotak Pos 37, Umbulharjo, Yogyakarta, DI Yogyakarta 55002',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Perdana Andika Putra',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031202] Danone ELN',
                customerLegalName: 'PT. SARIHUSADA GENERASI MAHARDHIKA',
                customerAddress: 'Jl. Kusumanegara 173 Kotak Pos 37, Umbulharjo, Yogyakarta, DI Yogyakarta 55002',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Ary Handayani',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031202] Danone ELN',
                customerLegalName: 'PT. NUTRICIA INDONESIA SEJAHTERA',
                customerAddress: 'Jl. Raya Bogor Km 26.6, Pasar Rebo, Jakarta Timur, DKI Jakarta Raya 13710',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Ary Handayani',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031109] BTN Inbound',
                customerLegalName: 'PT. BANK TABUNGAN NEGARA TBK.',
                customerAddress: 'Menara Bank BTN Jl. Gajah Mada 1 Lantai 15, Petojo Utara, Gambir, Jakarta Pusat 10130 (Divisi CXD)',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Adee Indriana D',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031205] DKT Intl Inbound',
                customerLegalName: 'YAYASAN DKT INDONESIA',
                customerAddress: 'RDTX Place Lt.10 Jl. Prof Dr. Satrio Kav 3, Karet Kuningan, Setiabudi, Kota Adm. Jakarta Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Fety Siti Fatimah',
                custTitle: 'Customer Experience Program \nManager',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031111] Midea Outbond Survey Serv',
                customerLegalName: 'GD MIDEA AIR-CONDITIONING EQUIPMENT CO., LTD.',
                customerAddress: 'GD MIDEA AIR-CONDITIONING EQUIPMENT CO. LTD, 528312, No. 22 Lingang Road, Beijiao Town, Shunde \nDistrict,Foshan City, Guangdong Province, China',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Ran',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[031113] Hana Bank Contact Center',
                customerLegalName: 'PT Bank KEB Hana Indonesia',
                customerAddress: 'Gedung Mangkuluhur  City Tower 1 Lt. GF Mezzanine 2\nJl. Gatot Subroto Kav 1-3, Karet, Semanggi, Setiabudi, Jakarta Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1.Fransisca Fenysia\n2. Ariyo Prakoso',
                custTitle: '1. Contact Center and Customer Care Head\n2. Personal Banking QA & Governance Head',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032101] Pristine8+',
                customerLegalName: 'PT. SUPER WAHANA TEHNO',
                customerAddress: 'JL. Lombok No.71 RT.004 RW.005, Gondangdia, Menteng, Jakarta Pusat, DKI Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Mohamad Arief Rizky',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032102] CBN',
                customerLegalName: 'PT. CYBERINDO ADITAMA',
                customerAddress: 'Gd. Cyber 2 Tower Lantai 33, Jl. HR. Rasuna Said Blok X-5 No. 13, Kuningan Timur, Setiabudi, Jakarta Selatan, DKI Jakarta Raya-12950',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Stephanus Jonatan',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032104] Omron',
                customerLegalName: 'PT. OMRON HEALTHCARE INDONESIA (CC)',
                customerAddress: 'Gd. Perkantoran Bidakara 1 Lt. 22, Jl. Jend. Gatot Subroto Kav. 71-73, Menteng Dalam, Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Tomoaki Watanabe, Fanny Himawan',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT. INDOFOOD CBP SUKSES MAKMUR TBK.',
                customerAddress: 'Sudirman Plaza Indofood Tower Lantai 23\nJl. Jend. Sudirman Kav. 76-78, Setiabudi\nJakarta Selatan 12910',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Fierman Authar, Serimawarnita Sitepu, Etyk Sri Hartuti, Bangun Widiyanto, Sri Pur R Pratiwi',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT INDOLAKTO',
                customerAddress: 'Jl. Raya Bogor KM 26,6, Pekayon, Pasar Rebo, Kota ADM Jakarta Timur, DKI Jakarta, 13710',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Vicky Leandres\n2. Putri Utami',
                custTitle: '1. Marketing Service Manager \n2. Trade Marketing Manager Food',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT. OJI INDO MAKMUR PERKASA',
                customerAddress: 'Gd. Sudirman Plaza - Indofood Tower Lt. 9, Jl. Jend. Sudirman Kav. 76-78, Setiabudi, Setiabudi, Jakarta  Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Sylvia Kuntjoro',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT INDOFOOD FORTUNA MAKMUR',
                customerAddress: 'Gedung Sudirman Plaza - Indofood Tower Lt. 23, Jl. Jendral Sudirman Kav 76-78, Setiabudi, Jakarta Selatan, DKI Jakarta, 12910',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Christopher A. Tiono',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT ANUGERAH INDOFOOD BAROKAH MAKMUR',
                customerAddress: 'Gedung Chase Plaza Lt 11 Jl. Jend Sudirman Kav. 21, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Edwin Sumitra',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT NUGRAHA INDAH CITARASA INDONESIA',
                customerAddress: 'Gedung Ariobimo Sentral - HR Rasuna Said Kav 5 Blok X-2, Kuningan Timur, Setiabudi, Jakarta Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Devi Asman',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032301] Indofood',
                customerLegalName: 'PT INDOFOOD SUKSES MAKMUR TBK',
                customerAddress: 'Gedung Indofood Tower Lt. 27 - Sudirman Plaza Kav 76-78, Kel Stiabudi, Kec Setiabudi, Kota Adm Jakarta Selatan, DKI Jakarta 12910',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Andriana',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032401] Nestle Contact Center',
                customerLegalName: 'PT. NESTLE INDONESIA',
                customerAddress: 'Wisma Nestle 6th Floor, Arkadia Office Park Tower C, \nJl. TB Simatupang Kav. 88, Pasar Minggu, Jakarta Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Gemmala Sofia',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032109] Trakindo',
                customerLegalName: 'PT. TRAKINDO UTAMA',
                customerAddress: 'Gedung TMT 1,  11-17 Floor, Jl. Cilandak  KKO No.1, Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Moch. Hadianto, Tari Rusbianti',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032109] Trakindo',
                customerLegalName: 'PT. TRI SWARDANA UTAMA',
                customerAddress: 'Gedung TMT 1 Lt. 1 Jl. Cilandak KKO 1, Cilandak Timur, Pasar Minggu, Jakarta Selatan, Jakarta 12560',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Dimas D Putra',
                custTitle: 'Sr. Supervisor Marketing',
                subPrintName: 'Diana Turnip',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032103] Unicharm',
                customerLegalName: 'PT. UNI-CHARM INDONESIA TBK.',
                customerAddress: 'Gedung Sinarmas MSIG Tower Lt. 42, Jl. Jenderal Sudirman Kav. 21 RT. 12 RW. 01. Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Emelda Surijono',
                custTitle: '',
                subPrintName: 'Diana Turnip',
                subTitle: 'Departement Head'
            },
            {
                projectName: '[031103] Hitachi - Inbound Service',
                customerLegalName: 'TRANSCOSMOS MALAYSIA SDN. BHD.',
                customerAddress: 'Level 20 Menara Shell No. 211, Jalan Tun Sambanthan  50470 Kuala Lumpur, Malaysia',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Fukushima Takahiro',
                custTitle: '',
                subPrintName: 'Kazuya Shibamoto',
                subTitle: ''
            },
            {
                projectName: '[031106] Hitachi - HCMI',
                customerLegalName: 'HITACHI CONSTRUCTION MACHINERY INDONESIA',
                customerAddress: 'Jl. Raya Cibitung KM 48,8 Kalijaya, Kalijaya, Cikarang Barat Kab. Bekasi Jawa Barat 17849',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Ehara Fumiya',
                custTitle: '',
                subPrintName: 'Kazuya Shibamoto',
                subTitle: ''
            },
            {
                projectName: '[031107] Hitachi - TMMI',
                customerLegalName: 'PT TOYOTA MOTOR MANUFACTURING INDONESIA',
                customerAddress: 'Jl. Laks. Yos Sudarso, Sunter ll, Jakarta 14330, Indonesia',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Dudi Ahmad Husen',
                custTitle: '',
                subPrintName: 'Kazuya Shibamoto',
                subTitle: ''
            },
            {
                projectName: '[033105] Contact Center P&C Sampoerna',
                customerLegalName: 'PT. HANJAYA MANDALA SAMPOERNA TBK',
                customerAddress: 'Jl. Rungkut Industri Raya No.18, Gunung Anyar, Gunung Anyar, Surabaya',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Livia Vionita',
                custTitle: '',
                subPrintName: 'Kazuya Shibamoto',
                subTitle: 'Division Head'
            },
            {
                projectName: '[033108] HM Sampoerna – P&C Adm Project',
                customerLegalName: 'PT. HANJAYA MANDALA SAMPOERNA TBK',
                customerAddress: 'Jl. Rungkut Industri Raya No.18, Gunung Anyar, Gunung Anyar, Surabaya',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Shandy Alicia Gunawan',
                custTitle: '',
                subPrintName: 'Kazuya Shibamoto',
                subTitle: 'Division Head'
            },
            {
                projectName: '[061101] Ajinomoto',
                customerLegalName: 'PT. AJINOMOTO INDONESIA',
                customerAddress: 'Jl. Laksda. Yos Sudarso No.77-78, RT.03/RW.11, Sunter Jaya, Kec. Tanjung Priok, Jakarta Utara',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Fitri Lestari  \n2. Arya Setiadi\n3. Waldi Darma\n4. Nita Dewi',
                custTitle: '',
                subPrintName: 'Kazuya Shibamoto',
                subTitle: 'Division Head'
            },
            {
                projectName: '[035101] Halo BCA QA2',
                customerLegalName: 'PT. BANK CENTRAL ASIA TBK.',
                customerAddress: 'Menara BCA, Grand Indonesia, Jl. MH Thamrin No. 01, Menteng, Menteng, Jakarta Pusat',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Fery Ferdiansyah',
                custTitle: 'Vice President',
                subPrintName: 'Lukianto Dwi Wibowo',
                subTitle: 'Departement Head'
            },
            {
                projectName: '[035104] BCA Inbound Service',
                customerLegalName: 'PT. BANK CENTRAL ASIA TBK.',
                customerAddress: 'Menara BCA, Grand Indonesia, Jl. MH Thamrin No. 01, Menteng, Menteng, Jakarta Pusat',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Fery Ferdiansyah',
                custTitle: 'Vice President',
                subPrintName: 'Lukianto Dwi Wibowo',
                subTitle: 'Departement Head'
            },
            {
                projectName: '[032402] OCBC',
                customerLegalName: 'PT Bank OCBC NISP',
                customerAddress: 'Jl. Prof Dr. Satrio, 25, Karet Kuningan, Setiabudi, Jakarta Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'I Wayan Witarna',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[032303] BAF',
                customerLegalName: 'PT. BUSSAN AUTO FINANCE',
                customerAddress: 'Jl. Raya Tanjung Barat No. 121 RT. 014 RW. 004 Tanjung Barat Jagakarsa Jakarta Selatan DKI Jakarta 12530',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Tetty Manurung',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033101] Unilever Suara Konsumen',
                customerLegalName: 'PT. UNILEVER INDONESIA TBK',
                customerAddress: 'Grha Unilever, JL. BSD Boulevard Barat Green Office Park Kavling 3 BSD City, Tangerang 15345',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Widya Sari Amalia\n2. Sinta Ramani',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033104] KTB Mitsubishi Fuso',
                customerLegalName: 'PT. KRAMA YUDHA TIGA BERLIAN MOTORS',
                customerAddress: 'Jl. Jendral Ahmad Yani, Pulomas Kayu Putih - Pulo Gadung - Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Puja Hatigoran',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033106] Daikin',
                customerLegalName: 'PT. DAIKIN AIRCONDITIONING INDONESIA',
                customerAddress: 'Gedung Menara Astra Lt.7&8 Jl. Jend. Sudirman Kav 5-6 Karet Tengsin Tanah Abang, Jakarta Pusat',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Mahdodiansyah, \n2. Rinaldi Dorasman Gultom',
                custTitle: '1. Mahdodiansyah - \nService Planning Manager',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033107] Reckitt',
                customerLegalName: 'PT. MEAD JOHNSON INDONESIA',
                customerAddress: 'Gedung Treasury Tower, District 8, Lt 58, SCBD Lot 28, Jl. Jend Sudirman Kav. 52-53',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Ria Herlina',
                custTitle: 'CRM Manager',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033202] Hennge',
                customerLegalName: 'HENNGE K.K',
                customerAddress: 'Daiwa Shibuya Square 16-28, Nanpeidaicho, Shibuya-ku, Tokyo, 1500-0036, Japan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Yuricia Vebrina',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033203] Lotte Mart',
                customerLegalName: 'PT. LOTTE MART INDONESIA',
                customerAddress: 'Jl. Lingkar Luar Selatan Kav. 5-6, Kel. Susukan, Kec. Ciracas, Jakarta Timur 13750',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Tahsya Salsa Aliana',
                custTitle: 'Assistant Manager',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033203] Lotte Mart',
                customerLegalName: 'PT. LOTTE SHOPPING INDONESIA',
                customerAddress: 'Jl. Lingkar Luar Selatan Kav. 5-6, Kel. Susukan, Kec. Ciracas, Jakarta Timur 13750',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Tahsya Salsa Aliana',
                custTitle: 'Assistant Manager',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033301] ICI Paints',
                customerLegalName: 'PT. ICI PAINTS INDONESIA',
                customerAddress: 'Titan Center Lt.9 dan Lt.11, Boulevard Bintaro Jaya B.7/B.1 No.05, Bintaro Jaya Sektor 7 Tangerang',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Febriola Anastassia S',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033302] Dipo Star Finance',
                customerLegalName: 'PT. DIPO STAR FINANCE',
                customerAddress: 'Gedung Sentral Senayan II, Lantai 3, Jalan Asia Afrika No. 8, Tanah Abang, Jakarta, Indonesia',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Amba Kris Risamapta Gati',
                custTitle: 'Head of Customer Communication & Factoring Dept',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033305] Midtrans Contact Center',
                customerLegalName: 'PT. MIDTRANS',
                customerAddress: 'Pasaraya Blok M, Gedung B, Lantai 4, Jl. Iskandarsyah II No. 2, Melawai, Kebayoran Baru, Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Karlin Christina',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033307] Dipo Star Contact Center',
                customerLegalName: 'PT. DIPO STAR FINANCE',
                customerAddress: 'Gedung Sentral Senayan II, Lantai 3, Jalan Asia Afrika No. 8, Tanah Abang, Jakarta, Indonesia',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Ryantho',
                custTitle: 'OPL Operation Department Head',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033312] Miniso – Offshore Marketplace',
                customerLegalName: 'PT. MINISO INTERNASIONAL COMPANI',
                customerAddress: 'Gedung Puri Arta Prima Lantai 2, Jl. Lingkar Luar Barat Kav 35-36 Rawa Buaya Cengkareng',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Lucas Jin',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[033102] MMKSI Telesurvey',
                customerLegalName: 'PT. MITSUBISHI MOTORS KRAMA YUDHA SALES INDONESIA',
                customerAddress: 'Jl. Jend. A. Yani, Pulomas Kayu Putih - Pulo Gadung - Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Sahbana\n2. Gabrianto Fajar Sanjaya\n3. Jaka Saputra',
                custTitle: '',
                subPrintName: 'Herlina Yunaidi',
                subTitle: 'GM of Digital Marketing Division'
            },
            {
                projectName: '[033103] MMKSI - Inbound Call',
                customerLegalName: 'PT. MITSUBISHI MOTORS KRAMA YUDHA SALES INDONESIA',
                customerAddress: 'Jl. Jend. A. Yani, Pulomas Kayu Putih - Pulo Gadung - Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Sahbana',
                custTitle: '',
                subPrintName: 'Herlina Yunaidi',
                subTitle: 'GM of Digital Marketing Division'
            },
            {
                projectName: '[033309] Trifita Inbound CC',
                customerLegalName: 'PT. TRIFITA DETO MUARA BADAK',
                customerAddress: 'Jalan Raya Poros Muara Badak RT.010 Muara Badak Ulu, Muara Badak, Kab. Kutai Kertanegara, Kalimantan Timur',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Pramudya Pratama Wardoyo',
                custTitle: '',
                subPrintName: 'Aan Darmawan',
                subTitle: 'Departement Head'
            },
            {
                projectName: '[034202] Tiktok GEC MOD',
                customerLegalName: 'PT. TOKOPEDIA',
                customerAddress: 'Millennium Centennial Center, Lantai 28, Jalan Jend. Sudirman Kaveling 25, RT 010, RW 011, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta.',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Monica Febriana',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034301] Tiktok GEC PQL',
                customerLegalName: 'BD TikTok USA LLC',
                customerAddress: '5800 Bristol Pkwy, Suite 100, Culver City CA 90230',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Chris Yu',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034401] Tiktok GEC KG',
                customerLegalName: 'BD TikTok USA LLC',
                customerAddress: '5800 Bristol Pkwy, Suite 100, Culver City CA 90230',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Chris Yu',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034402] Tiktok GEC SEA',
                customerLegalName: 'PT. TOKOPEDIA',
                customerAddress: 'Millennium Centennial Center, Lantai 28, Jalan Jend. Sudirman Kaveling 25, RT 010, RW 011, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta.',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Monica Febriana',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034602] Tiktok GEC SPG',
                customerLegalName: 'PT. TOKOPEDIA',
                customerAddress: 'Millennium Centennial Center, Lantai 28, Jalan Jend. Sudirman Kaveling 25, RT 010, RW 011, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta.',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Monica Febriana',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034701] TikTok GEC- Seller Appeal /BNPL',
                customerLegalName: 'PT. TOKOPEDIA',
                customerAddress: 'Millennium Centennial Center, Lantai 28, Jalan Jend. Sudirman Kaveling 25, RT 010, RW 011, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta.',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Monica Febriana',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034801] TikTok GEC- SPS',
                customerLegalName: 'PT. TOKOPEDIA',
                customerAddress: 'Millennium Centennial Center, Lantai 28, Jalan Jend. Sudirman Kaveling 25, RT 010, RW 011, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta.',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Monica Febriana',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[035401] Temu',
                customerLegalName: 'RADIANCE SEA HONG KONG LIMITED',
                customerAddress: 'Unit 417, 4/F Lippo CTR Tower Two No.89, Queensway, Admiralty, Hong Kong',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Penny Wang',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[035401] Temu',
                customerLegalName: 'WHALECO TECHNOLOGY LIMITED',
                customerAddress: 'First Floor, 25 St Stephen\'s Green, Dublin 2, Ireland',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Penny Wang',
                custTitle: '',
                subPrintName: 'Gina Luciana',
                subTitle: 'General Manager'
            },
            {
                projectName: '[035401] Temu',
                customerLegalName: 'WHALECO INC.',
                customerAddress: 'Suite 355, 31 St. James Avenue Boston, Massachusetts 02116 USA',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Penny Wang',
                custTitle: '',
                subPrintName: 'Gina Luciana',
                subTitle: 'General Manager'
            },
            {
                projectName: '[035401] Temu',
                customerLegalName: 'WHALECO CANADA INC.',
                customerAddress: '785 - 8477 Bridgeport Road Richmond BC V6X 0S8 Canada',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Penny Wang',
                custTitle: '',
                subPrintName: 'Gina Luciana',
                subTitle: 'General Manager'
            },
            {
                projectName: '[036108] BTN Contact Center',
                customerLegalName: 'PT. BANK TABUNGAN NEGARA TBK.',
                customerAddress: 'Menara Bank BTN Jl. Gajah Mada 1 Lantai 15, Petojo Utara, Gambir, Jakarta Pusat 10130 (Divisi CXD)',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Adee Indriana D',
                custTitle: '',
                subPrintName: 'Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036117] Omron Labour Supply',
                customerLegalName: 'PT. OMRON HEALTHCARE INDONESIA (Labor)',
                customerAddress: 'Gd. Perkantoran Bidakara 1 Lt. 22, Jl. Jend. Gatot Subroto Kav. 71-73, Menteng Dalam, Jakarta',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Sisilia Mariestha Puspitadewi',
                custTitle: '',
                subPrintName: 'Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036119] OCBC IT Service desk',
                customerLegalName: 'PT Bank OCBC NISP',
                customerAddress: 'Jl. Prof Dr. Satrio, 25, Karet Kuningan, Setiabudi, Jakarta Selatan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Erni Yusnita, Rika Handayani, Denny Natanael G.',
                custTitle: '',
                subPrintName: 'Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036107] Chat Services Parama',
                customerLegalName: 'PT. PARANOVA GLOBAL OPTIMA',
                customerAddress: 'Jl. Ciledug Raya No.10, Ulujami, Kec. Pesanggrahan, Kota Adm. Jakarta Selatan, Daerah Khusus Ibukota',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Tessi Fathia Adam',
                custTitle: '',
                subPrintName: 'R. Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036109] Akulaku Tier 1&2',
                customerLegalName: 'PT. AKULAKU SILVRR INDONESIA',
                customerAddress: 'Gd. Sahid Sudirman Center Lt. 18 Jl. Jend Sudirman Kav. 86  Karet Tengsin, Tanah Abang',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Aditya Warman',
                custTitle: '',
                subPrintName: 'R. Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036110] Akulaku In-Out bound',
                customerLegalName: 'PT. AKULAKU FINANCE INDONESIA',
                customerAddress: 'Gd. Sahid Sudirman Center Lt. 11 Unit C, Jl. Jend Sudirman Kav. 86  Karet Tengsin, Tanah Abang',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Neil Pramana Putra Siadari',
                custTitle: '',
                subPrintName: 'R. Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036118] FitAja',
                customerLegalName: 'PT. FITAJA DIGITAL NUSANTARA',
                customerAddress: 'Gedung Lippo Kuningan Lantai 11 Jl. H.R. Rasuna Said Kav. B12 Karet Kuningan, Setiabudi Jakarta Sela',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Farid Fadhil Habibi',
                custTitle: 'AVP Health Tech & Managed Service',
                subPrintName: 'R. Firmansyah Irawan',
                subTitle: 'Department Head'
            },
            {
                projectName: '[036102] Traveloka Accom Acct Asst',
                customerLegalName: 'PT. TRINUSA TRAVELINDO',
                customerAddress: 'Traveloka Campus (d/h Green Office Park 1) South Tower, Lantai 2 Zone 10 Jl. Grand Boulevard BSD Green Office Park, Sampora, Cisauk, Kab. Tangerang, Banten, 15345',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Januria\n2. Cita Parahita\n3. Stevens Hendrajaya',
                custTitle: '',
                subPrintName: 'Angel Florence',
                subTitle: 'General Manager'
            },
            {
                projectName: '[036103] Traveloka Accom Prebuy',
                customerLegalName: 'PT. TRINUSA TRAVELINDO',
                customerAddress: 'Traveloka Campus (d/h Green Office Park 1) South Tower, Lantai 2 Zone 10 Jl. Grand Boulevard BSD Green Office Park, Sampora, Cisauk, Kab. Tangerang, Banten, 15345',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Sisca Natalia',
                custTitle: '',
                subPrintName: 'Angel Florence',
                subTitle: 'General Manager'
            },
            {
                projectName: '[036105] Traveloka Korean Interpreter',
                customerLegalName: 'PT. TRINUSA TRAVELINDO',
                customerAddress: 'Traveloka Campus (d/h Green Office Park 1) South Tower, Lantai 2 Zone 10 Jl. Grand Boulevard BSD Green Office Park, Sampora, Cisauk, Kab. Tangerang, Banten, 15345',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Jenny Son',
                custTitle: '',
                subPrintName: 'Angel Florence',
                subTitle: 'General Manager'
            },
            {
                projectName: '[036113] Lazada Manpower',
                customerLegalName: 'PT. ECART WEBPORTAL INDONESIA',
                customerAddress: 'Gedung Capital Place Office Tower Lt. 20 & 21, Jl. Jend. Gatot Subroto Kav 18, Kuningan Barat, Mampang Prapatan, Kota Adm Jakarta Selatan, DKI Jakarta, 12710',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Syarif Lee',
                custTitle: 'Head of Channel Experience, Lazada Group',
                subPrintName: 'Angel Florence',
                subTitle: 'General Manager'
            },
            {
                projectName: '[036120] Tiket.com Labour Supply',
                customerLegalName: 'PT. GLOBAL TIKET NETWORK',
                customerAddress: 'Gedung Wisma Barito Pacific II Lt.8 Jl Letjed S. Parman KAV 60, Slipi, Palmerah, Kota Adm Jakarta Barat, DKI Jakarta, 11410',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Rachmat Robiansyah',
                custTitle: 'Customer Care Operations Manager',
                subPrintName: 'Angel Florence',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039101] Lazada',
                customerLegalName: 'PT. ECART WEBPORTAL INDONESIA',
                customerAddress: 'Gedung Capital Place Office Tower Lt. 20 & 21, Jl. Jend. Gatot Subroto Kav 18, Kuningan Barat, Mampang Prapatan, Kota Adm Jakarta Selatan, DKI Jakarta, 12710',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Syarif Lee',
                custTitle: 'Head of Channel Experience, Lazada Group',
                subPrintName: 'Janice Valicia',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039102] Lazada BizRisk',
                customerLegalName: 'LAZADA SOUTH EAST ASIA Pte. Ltd.',
                customerAddress: '51 Bras Basah Road, #01-21, LAZADA ONE, Singapore 189554',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Syarif Lee',
                custTitle: 'Head of Channel Experience, Lazada Group',
                subPrintName: 'Janice Valicia',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039201] Trip.com',
                customerLegalName: 'Trip.com Travel Singapore Pte. Ltd.',
                customerAddress: 'Unit No. #29-01, 30 Raffles Place, Singapore 048622',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Lizzy Li',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[081102] Trip.com CS',
                customerLegalName: 'Trip.com Travel Singapore Pte. Ltd.',
                customerAddress: 'Unit No. #29-01, 30 Raffles Place, Singapore 048622',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Judy Zhu',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039202] MAP Active',
                customerLegalName: 'PT. MAP AKTIF ADIPERKASA TBK.',
                customerAddress: 'GEDUNG SAHID SUDIRMAN CENTER LT.26, JL JEND. SUDIRMAN KAV 86 RT. 000 RW. 000, KARET TENGSIN, TANAH ABANG, KOTA ADM. JAKARTA PUSAT, DKI JAKARTA',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Vashti Anggita',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039202] MAP Active',
                customerLegalName: 'MAP ACTIVE ADIPERKASA LIMITED',
                customerAddress: '43, Thai CC Tower, Room No. A144-A148 14th Floor, South Sathon Road, Yan-Nawa Sub-district Sathon District, Bangkok, Thailand',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Eyvette M. Tung',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039202] MAP Active',
                customerLegalName: 'NOBLE FOOTWEAR (THAILAND) LTD.',
                customerAddress: '43, Thai CC Tower, Room No. A144-A148 14th Floor, South Sathon Road, Yan-Nawa Sub-district Sathon District, Bangkok, Thailand',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Eyvette M. Tung',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039202] MAP Active',
                customerLegalName: 'PLANET SPORTS INC.',
                customerAddress: '19-21 Floor |1 Proscenium Estrella Drive Corner J.P. Rizal St. Rockwell Center Guadalupe Viejo 1211 City of Makati NCR,Fourth District Philippines',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Eyvette M. Tung',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039204] Anker CCS',
                customerLegalName: 'ANKER MEA - FZE',
                customerAddress: 'DSO-HQ-E2-201-205,Dubai Silicon Oasis Dubai,United Arab Emirates',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Shelley Chu',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[039301] Tiket.com',
                customerLegalName: 'PT. GLOBAL TIKET NETWORK',
                customerAddress: 'Gedung Wisma Barito Pacific II Lt.8 Jl Letjed S. Parman KAV 60, Slipi, Palmerah, Kota Adm Jakarta Barat, DKI Jakarta, 11410',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Rachmat Robiansyah',
                custTitle: 'Customer Care Operations Manager',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[081101] Binus',
                customerLegalName: 'YAYASAN BINA NUSANTARA',
                customerAddress: 'JL KH. SYAHDAN, 9, KEMANGGISAN, PAL MERAH, KOTA ADM. JAKARTA BARAT, DKI JAKARTA, 11480',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Vivid Dianningsih\n2. Antonius Saputra\n3. Binsar Socrates',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[081101] Binus',
                customerLegalName: 'BINA NUSANTARA',
                customerAddress: 'JL. HANG LEKIR I, 6, GELORA, TANAH ABANG, KOTA ADM, JAKARTA PUSAT, DKI JAKARTA, 10270',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Christian Wahyu Berlian',
                custTitle: '',
                subPrintName: 'Abdul Wahab',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034501] #N/A',
                customerLegalName: 'PT. TOKOPEDIA',
                customerAddress: 'Millennium Centennial Center, Lantai 28, Jalan Jend. Sudirman Kaveling 25, RT 010, RW 011, Karet, Setiabudi, Kota Adm. Jakarta Selatan, DKI Jakarta.',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: 'Monica Febriana',
                custTitle: '',
                subPrintName: 'Wildan Adli',
                subTitle: 'General Manager'
            },
            {
                projectName: '[034104] #N/A',
                customerLegalName: 'PT. SHOPEE INTERNATIONAL INDONESIA',
                customerAddress: 'Trinity Tower 21st Floor, Jl. H. R. Rasuna Said Kav. C22 Blok II B RT.000 / RW.000 Karet Kuningan',
                workDescription: '',
                poNumber: '',
                ppnPercent: '11',
                custPrintName: '1. Dina Agustina\n2. Mabun Ambar Widiatmoko',
                custTitle: '',
                subPrintName: 'Angel Florence',
                subTitle: 'General Manager'
            }
        ];

        function setLibFormMode(mode) {
            libFormMode = mode;
            document.getElementById('libBtnViewMode').classList.toggle('active', mode === 'view');
            document.getElementById('libBtnEditMode').classList.toggle('active', mode === 'edit');
            document.getElementById('btnSaveLibEntry').style.display = mode === 'edit' ? 'inline-flex' : 'none';
            renderLibFields();
        }

        function renderLibFields() {
            const containers = document.querySelectorAll('.bak-lib-field-container');
            containers.forEach(c => {
                const key = c.getAttribute('data-lib-field');
                const val = libFormState[key] || '';
                if (libFormMode === 'view') {
                    const display = val ? val : '—';
                    c.innerHTML = `<div class="bak-field-value ${val ? '' : 'is-empty'}">${display}</div>`;
                } else {
                    const ph = key === 'projectName' ? 'Contoh: [031102] Panasonic — Inhealth Tower' : 'Masukkan...';
                    c.innerHTML = `<input type="text" class="bak-field-input" value="${val.replace(/"/g, '&quot;')}" placeholder="${ph}" oninput="libFormState['${key}']=this.value">`;
                }
            });
        }

        function saveLibFormToList() {
            if (!libFormState.projectName.trim() || !libFormState.customerLegalName.trim()) {
                showToast('Nama Project dan Customer Legal Name wajib diisi');
                return;
            }
            const copy = { ...libFormState };
            if (libEditingIdx >= 0) {
                libSavedList[libEditingIdx] = copy;
                libEditingIdx = -1;
                showToast('Data Library BAK berhasil diperbarui');
            } else {
                libSavedList.unshift(copy);
                showToast('Data baru berhasil ditambahkan ke List Library BAK');
            }
            setLibFormMode('view');
            renderLibraryTable();
        }

        function loadLibEntryToForm(idx, editAfter) {
            libEditingIdx = editAfter ? idx : -1;
            libFormState = { ...libSavedList[idx] };
            setLibFormMode(editAfter ? 'edit' : 'view');
            showToast(`Data "${libFormState.projectName}" dimuat ke form`);
        }

        function deleteLibEntry(idx) {
            const name = libSavedList[idx].projectName;
            libSavedList.splice(idx, 1);
            renderLibraryTable();
            showToast(`Data "${name}" dihapus dari list`);
        }

        function renderLibraryTable() {
            document.getElementById('libListCountBadge').textContent = `${libSavedList.length} items`;
            document.getElementById('libraryCountBadge').textContent = libSavedList.length;

            document.getElementById('libraryTableBody').innerHTML = libSavedList.map((item, idx) => `
                <tr>
                    <td class="text-muted">${idx + 1}</td>
                    <td class="fw-semibold text-dark">${item.projectName || '—'}</td>
                    <td>${item.customerLegalName || '—'}</td>
                    <td class="${item.customerAddress ? '' : 'td-muted'}">${item.customerAddress || '—'}</td>
                    <td class="${item.workDescription ? '' : 'td-muted'}">${item.workDescription || '—'}</td>
                    <td class="font-monospace ${item.poNumber ? '' : 'td-muted'}">${item.poNumber || '—'}</td>
                    <td class="td-num">${item.ppnPercent || '11'}%</td>
                    <td>
                        <div class="fw-semibold text-dark">${item.custPrintName || '—'}</div>
                        <small class="text-muted">${item.custTitle || ''}</small>
                    </td>
                    <td>
                        <div class="fw-semibold text-dark">${item.subPrintName || '—'}</div>
                        <small class="text-muted">${item.subTitle || ''}</small>
                    </td>
                    <td>
                        <div class="d-flex gap-1">
                            <button type="button" class="btn-preview" style="height: 28px; padding: 0 10px; font-size: 11px;" onclick="loadLibEntryToForm(${idx}, false)">
                                <i class="bi bi-eye"></i> View
                            </button>
                            <button type="button" class="btn-history" style="height: 28px; padding: 0 10px; font-size: 11px;" onclick="loadLibEntryToForm(${idx}, true)">
                                <i class="bi bi-pencil"></i> Edit
                            </button>
                            <button type="button" class="btn-preview text-danger" style="height: 28px; padding: 0 8px; font-size: 11px;" onclick="deleteLibEntry(${idx})" title="Hapus">
                                <i class="bi bi-trash"></i>
                            </button>
                        </div>
                    </td>
                </tr>
            `).join('');
        }

        function switchLibSubMenu(sub) {
            document.getElementById('libSideBtnCorespondent').classList.toggle('active', sub === 'corespondent');
            document.getElementById('libSideBtnServiceType').classList.toggle('active', sub === 'serviceType');
            document.getElementById('libSideBtnSupport').classList.toggle('active', sub === 'support');
            document.getElementById('libSideBtnLogic').classList.toggle('active', sub === 'logic');
            document.getElementById('libSubPanelCorespondent').style.display = sub === 'corespondent' ? 'block' : 'none';
            document.getElementById('libSubPanelServiceType').style.display = sub === 'serviceType' ? 'block' : 'none';
            document.getElementById('libSubPanelSupport').style.display = sub === 'support' ? 'block' : 'none';
            document.getElementById('libSubPanelLogic').style.display = sub === 'logic' ? 'block' : 'none';
            if (sub === 'serviceType') renderServiceTypeMasterTable();
            if (sub === 'support') renderSupportMasterTable();
            if (sub === 'logic') {
                renderLogicMasterTable();
                renderOtLogicMasterTable();
            }
        }

        function renderServiceTypeMasterTable() {
            const tbody = document.getElementById('svcMasterTableBody');
            const filterSel = document.getElementById('svcMasterProjectSelect');
            if (!tbody) return;
            const filterCode = filterSel ? filterSel.value : '__ALL__';
            const rowsHtml = [];
            let no = 1;
            PROJECTS.forEach(p => {
                if (filterCode !== '__ALL__' && p.code !== filterCode) return;
                const svcs = getProjectServices(p.code);
                svcs.forEach(s => {
                    rowsHtml.push(`
                        <tr>
                            <td class="excel-rownum">${no++}</td>
                            <td class="px-2">
                                <div class="fw-bold text-dark" style="font-size:12px;">[${p.code}]</div>
                                <div class="text-muted" style="font-size:11px;">${p.name}</div>
                            </td>
                            <td>
                                <input type="text" class="excel-cell-input fw-semibold" style="min-width:280px;" value="${String(s.name || '').replace(/"/g, '&quot;')}" placeholder="Ketik nama Type of Service / File BAK..." oninput="renameServiceFromMaster('${p.code}', '${s.id}', this.value)">
                            </td>
                            <td class="text-center">
                                <span class="badge-items">${(s.supportFiles || []).length} support file</span>
                            </td>
                            <td class="text-center">
                                <div class="d-flex gap-1 justify-content-center">
                                    <button type="button" class="btn btn-sm btn-outline-success" style="font-size:10.5px; padding:2px 8px;" onclick="jumpToSupportChecklist('${p.code}', '${s.id}')" title="Atur Support File untuk BAK ini">
                                        <i class="bi bi-check2-square me-1"></i>Support
                                    </button>
                                    <button type="button" class="btn btn-sm btn-outline-danger" style="font-size:10.5px; padding:2px 7px;" onclick="deleteServiceFromMaster('${p.code}', '${s.id}')" title="Hapus Type of Service">
                                        <i class="bi bi-trash"></i>
                                    </button>
                                </div>
                            </td>
                        </tr>
                    `);
                });
            });
            tbody.innerHTML = rowsHtml.join('');
            const cntEl = document.getElementById('svcMasterCountBadge');
            if (cntEl) cntEl.textContent = `${no - 1} file BAK`;
        }

        function addServiceFromMaster() {
            const filterSel = document.getElementById('svcMasterProjectSelect');
            const pCode = (filterSel && filterSel.value !== '__ALL__') ? filterSel.value : PROJECTS[state.projectIndex].code;
            const svcs = getProjectServices(pCode);
            const nextNo = svcs.length + 1;
            const newId = 'svc-' + Date.now();
            svcs.push({ id: newId, name: `Type of Service ${nextNo} (BAK ${nextNo})`, supportFiles: ['Database HC'] });
            if (PROJECTS[state.projectIndex].code === pCode) renderServiceSelectors();
            renderServiceTypeMasterTable();
            showToast(`Type of Service baru ditambahkan ke [${pCode}]!`);
        }

        function renameServiceFromMaster(pCode, svcId, newName) {
            const svcs = getProjectServices(pCode);
            const svc = svcs.find(s => s.id === svcId);
            if (!svc) return;
            svc.name = newName;
            if (PROJECTS[state.projectIndex].code === pCode) renderServiceSelectors();
        }

        function deleteServiceFromMaster(pCode, svcId) {
            const svcs = getProjectServices(pCode);
            if (svcs.length <= 1) {
                showToast('Minimal harus ada 1 Type of Service / File BAK per Project');
                return;
            }
            const idx = svcs.findIndex(s => s.id === svcId);
            if (idx >= 0) svcs.splice(idx, 1);
            if (PROJECTS[state.projectIndex].code === pCode) {
                activeServiceId = svcs[0].id;
                revenueServiceFilter = svcs[0].id;
                renderInputSubTabBar();
                if (typeof renderLinesTable === 'function') renderLinesTable();
            }
            renderServiceTypeMasterTable();
            showToast('Type of Service berhasil dihapus');
        }

        function jumpToSupportChecklist(pCode, svcId) {
            const supSel = document.getElementById('supProjectSelect');
            if (supSel) supSel.value = pCode;
            supSelectedServiceId = svcId;
            switchLibSubMenu('support');
        }

        function switchLogicFileTab(tab) {
            ['waba', 'overtime', 'telco'].forEach(k => {
                const cap = k.charAt(0).toUpperCase() + k.slice(1);
                const btn = document.getElementById('logicTabBtn' + cap);
                const pnl = document.getElementById('logicTabPanel' + cap);
                if (btn) btn.classList.toggle('active', k === tab);
                if (pnl) pnl.style.display = k === tab ? 'block' : 'none';
            });
            if (tab === 'overtime') renderOtLogicMasterTable();
        }

        const projectLogicMaster = {
            '031102': {
                fileName: 'Quotation_WABA_Panasonic_2026_Rev1.jpg',
                fileUrl: '',
                uraian: [
                    '[RULE WABA QUOTATION — PANASONIC 2026]',
                    '1. Setup & Integration WABA TransCXP (OTC) | Category: Manual | Unit Price: Rp 7.500.000 | Qty: 1 | Amount: Qty * Unit Price',
                    '2. Discount (OTC) | Category: Manual | Unit Price: -Rp 1.000.000 | Qty: 1 | Amount: -Rp 1.000.000',
                    '3. Monthly Dedicated Server cost | Category: Manual | Unit Price: Rp 1.750.000 | Qty: 1 | Amount: Qty * Unit Price',
                    '4. WhatsApp - Marketing / delivered message (minimum 1000 traffic) | Category: Marketing (OUTBOUND: Category=MARKETING, Status=delivered/read) | Unit Price: Rp 800 | Min Qty: 1000 | Formula: MAX(1000, raw_count) * 800',
                    '5. WhatsApp Utility / delivered message (minimum 1000 traffic) | Category: Utility (OUTBOUND: Category=UTILITY, Status=delivered/read) | Unit Price: Rp 500 | Min Qty: 1000 | Formula: MAX(1000, raw_count) * 500',
                    '6. WhatsApp Authentication / delivered message | Category: Authentication (OUTBOUND: Category=AUTHENTICATION, Status=delivered/read) | Unit Price: Rp 500 | Min Qty: 0 (charge as usage) | Formula: raw_count * 500',
                    '7. WhatsApp Service Inbound (minimum 1000 traffic) | Category: Service (INBOUND: Status=received / 1-sheet Category=SERVICE) | Unit Price: Rp 50 | Min Qty: 1000 | Formula: MAX(1000, raw_count) * 50'
                ].join('\n'),
                validation: 'YES',
                backendSyncedAt: 'Synced (Active)',
                rules: [
                    { item: 'Setup & Integration WABA TransCXP with Scheduler system PGI (5 Mandays)', category: 'manual', unitPrice: 7500000, qty: 1 },
                    { item: 'Discount', category: 'manual', unitPrice: -1000000, qty: 1 },
                    { item: 'Monthly Dedicated Server cost', category: 'manual', unitPrice: 1750000, qty: 1 },
                    { item: 'WhatsApp - Marketing / delivered message (minimum 1000 traffic)', category: 'marketing', unitPrice: 800, qty: 1000 },
                    { item: 'WhatsApp Utility / delivered message (minimum 1000 traffic)', category: 'utility', unitPrice: 500, qty: 1000 },
                    { item: 'WhatsApp Authentication / delivered message', category: 'authentication', unitPrice: 500, qty: 0 },
                    { item: 'WhatsApp Service Inbound (minimum 1000 traffic)', category: 'service', unitPrice: 50, qty: 1000 }
                ]
            },
            '039301': { fileName: '', fileUrl: '', uraian: '', validation: '', backendSyncedAt: '', rules: [] },
            '033106': { fileName: '', fileUrl: '', uraian: '', validation: '', backendSyncedAt: '', rules: [] },
            '022988': { fileName: '', fileUrl: '', uraian: '', validation: '', backendSyncedAt: '', rules: [] }
        };

        function parseOcrNumber(token) {
            if (!token) return null;
            const neg = /^-/.test(token.trim());
            const digits = token.replace(/[^0-9]/g, '');
            if (!digits) return null;
            const n = Number(digits);
            return neg ? -n : n;
        }

        function buildUraianFromOcrText(pObj, fileName, ocrText) {
            const rawLines = String(ocrText || '')
                .split(/\r?\n/)
                .map(l => l.replace(/\s+/g, ' ').trim())
                .filter(Boolean);

            const titleLine = rawLines.find(l => /^title\s*:/i.test(l)) || '';
            const itemRules = [];
            const termsList = [];
            let inTermsSection = false;
            let billingScope = '';

            const isNoiseLine = (l) => {
                const low = l.toLowerCase();
                return /(ref\s*no|date\s*:|attn\s*:|from\s*:|title\s*:|currency\s*:|unit\s*price|transcosmos|sales\s*&?\s*marketing|mandiri\s+inhealth|cibis|jl\.\s*prof|mega\s+kuningan|jakarta|\btel\b[\s:.-]*\d|\bfax\b[\s:.-]*\d|total\s+waba|total\s+yearly)/i.test(low)
                    || /^(no\b|qty\b|amount\b|quotation\b)/i.test(low)
                    || (/\b(floor|kav\b|indonesia\b)\b/i.test(low) && !/(dashboard|license|push\s*message|incoming|whatsapp|marketing|utility|authentication|service|setup|discount|server|ppn|tax|minimum|exceed)/i.test(low));
            };

            for (let idx = 0; idx < rawLines.length; idx++) {
                const line = rawLines[idx];
                const low = line.toLowerCase();

                if (/one time cost|\(otc\)/i.test(low)) billingScope = 'OTC (One Time Cost)';
                else if (/monthly fee/i.test(low)) billingScope = 'Monthly Fee';

                if (/^(terms\s*&?\s*conditions?|term\s*&?\s*condition|syarat\s*&?\s*ketentuan|notes?\s*:|catatan\s*:)/i.test(line)) {
                    inTermsSection = true;
                    termsList.push(line);
                    continue;
                }
                if (inTermsSection) {
                    if (!isNoiseLine(line)) termsList.push(line);
                    continue;
                }

                // Utamakan Terms & Conditions yang berdampak ke tagihan / pajak / minimum
                if (/^(if exceed|minimum|min\s*rp|total\s+waba.*min|validity|payment|ppn|tax|exclude|include)/i.test(low) || /\b(exclude|include)\s+ppn\b/i.test(low)) {
                    termsList.push(line);
                    if (/if exceed/i.test(low) && itemRules.length) {
                        const prev = itemRules[itemRules.length - 1];
                        prev.note = prev.note ? `${prev.note}; ${line}` : line;
                    }
                    continue;
                }

                if (isNoiseLine(line)) continue;

                // Cari angka harga/qty di baris item (Wajib: Item + Unit Price / Qty / Charge as usage)
                const hasChargeAsUsage = /charge\s+as\s+usage/i.test(low);
                const numTokens = line.match(/-?\d{1,3}(?:[.,]\d{3})+|-?\d+/g) || [];
                const isKnownItem = /(setup|integration|discount|server|marketing|utility|authentication|auth|inbound|service|overtime|telco|mandays)/i.test(low);

                if ((numTokens.length >= 1 && isKnownItem) || numTokens.length >= 2) {
                    let itemName = line
                        .replace(/^(?:[a-e]|\d+)\s+(?=[A-Za-z])/i, '')
                        .replace(/\s+charge\s+as\s+usage.*$/i, '')
                        .replace(/\s+-?\d{1,3}(?:[.,]\d{3})*(?:\s+-?\d{1,3}(?:[.,]\d{3})*){0,3}\s*$/, '')
                        .trim();
                    if (!itemName) itemName = line;

                    let extraNote = '';
                    if (idx + 1 < rawLines.length && /^if exceed/i.test(rawLines[idx + 1])) {
                        extraNote = rawLines[idx + 1];
                        termsList.push(rawLines[idx + 1]);
                        idx++;
                    }

                    const nums = numTokens.map(parseOcrNumber).filter(n => n !== null);
                    let unitPrice = nums.length ? nums[0] : 0;
                    let qtyVal = 1;
                    let minQty = 0;

                    if (hasChargeAsUsage) {
                        qtyVal = 0;
                        minQty = 0;
                        extraNote = extraNote ? `${extraNote}; Charge as usage` : 'Charge as usage (tanpa minimum)';
                    } else if (nums.length >= 2) {
                        unitPrice = nums[0];
                        qtyVal = Math.abs(nums[1]);
                    }

                    const cat = detectWabaCategoryFromText(itemName) || 'manual';
                    const textMin = detectWabaMinQtyFromText(itemName + ' ' + extraNote);
                    if (textMin > 0) {
                        minQty = textMin;
                    } else if (cat !== 'manual' && !hasChargeAsUsage && qtyVal >= 100) {
                        minQty = qtyVal;
                        if (!/minimum/i.test(itemName)) itemName += ` (minimum ${minQty} traffic)`;
                    }

                    itemRules.push({
                        item: itemName,
                        category: cat,
                        unitPrice,
                        qty: hasChargeAsUsage ? 0 : (minQty || qtyVal || 1),
                        minQty,
                        chargeAsUsage: hasChargeAsUsage,
                        scope: billingScope || (cat === 'manual' ? 'OTC / Fixed' : 'Monthly'),
                        note: extraNote
                    });
                }
            }

            const out = [
                `[LOGIC TERFILTER (WAJIB BACA) — ${pObj.name.toUpperCase()}]`,
                `Source File: ${fileName}`
            ];
            if (titleLine) out.push(titleLine);

            out.push('');
            out.push('=== 1. ITEM, HARGA & ATURAN QTY (WAJIB) ===');
            if (itemRules.length) {
                itemRules.forEach((r, idx) => {
                    const catLabel = r.category === 'marketing'
                        ? 'Marketing (OUTBOUND: Category=MARKETING, Status=delivered/read)'
                        : r.category === 'utility'
                            ? 'Utility (OUTBOUND: Category=UTILITY, Status=delivered/read)'
                            : r.category === 'authentication'
                                ? 'Authentication (OUTBOUND: Category=AUTHENTICATION, Status=delivered/read)'
                                : r.category === 'service'
                                    ? 'Service (INBOUND: Status=received / 1-sheet Category=SERVICE)'
                                    : `Manual (${r.scope})`;
                    const priceStr = r.unitPrice < 0 ? `-Rp ${fmtIdr(Math.abs(r.unitPrice))}` : `Rp ${fmtIdr(r.unitPrice)}`;
                    const checkWarn = r.unitPrice === 0 ? ' [PERLU CEK: Unit Price 0]' : '';
                    const qtyRule = r.chargeAsUsage
                        ? 'Min Qty: 0 (charge as usage) | Formula: raw_count * Unit Price'
                        : (r.minQty > 0
                            ? `Min Qty: ${r.minQty} | Formula: MAX(${r.minQty}, raw_count) * Unit Price`
                            : `Qty: ${r.qty} | Formula: Qty * Unit Price`);
                    const noteStr = r.note ? ` | T&C: ${r.note}` : '';
                    out.push(`${idx + 1}. ${r.item} | Category: ${catLabel} | Unit Price: ${priceStr}${checkWarn} | ${qtyRule}${noteStr}`);
                });
            } else {
                out.push('[PERLU CEK] Belum ada item & harga wajib yang terbaca otomatis dari gambar. Silakan input/koreksi manual di sini (format: 1. Nama Item | Category: ... | Unit Price: Rp ... | Min Qty: ...).');
            }

            out.push('');
            out.push('=== 2. TERMS & CONDITIONS (RELEVAN TAGIHAN) ===');
            const cleanTerms = [...new Set(
                termsList
                    .map(t => t.replace(/^[-•>\s]+/, '').trim())
                    .filter(t => t && !/^(terms\s*&?\s*conditions?|term\s*&?\s*condition|syarat\s*&?\s*ketentuan|notes?|catatan)\s*:?$/i.test(t))
            )];
            if (cleanTerms.length) {
                let termNo = itemRules.length + 1;
                cleanTerms.forEach(t => {
                    out.push(`${termNo}. [T&C] ${t}`);
                    termNo++;
                });
            } else {
                out.push('- Tidak ada Terms & Conditions khusus (PPN / Minimum / If Exceed) yang terbaca.');
            }
            return out.join('\n');
        }

        function preprocessImageForOcr(dataUrl) {
            return new Promise(resolve => {
                const img = new Image();
                img.onload = () => {
                    try {
                        const scale = img.width < 1600 ? 2 : 1;
                        const canvas = document.createElement('canvas');
                        canvas.width = Math.round(img.width * scale);
                        canvas.height = Math.round(img.height * scale);
                        const ctx = canvas.getContext('2d');
                        ctx.fillStyle = '#FFFFFF';
                        ctx.fillRect(0, 0, canvas.width, canvas.height);
                        ctx.filter = 'grayscale(100%) contrast(135%)';
                        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
                        resolve(canvas);
                    } catch (e) {
                        resolve(dataUrl);
                    }
                };
                img.onerror = () => resolve(dataUrl);
                img.src = dataUrl;
            });
        }

        async function extractTextFromQuotationFile(source, fileType, fileName, onProgress) {
            if (/^image\//i.test(fileType) || typeof source === 'string') {
                if (typeof Tesseract === 'undefined') {
                    throw new Error('Library OCR (Tesseract.js) belum termuat.');
                }
                const ocrInput = typeof source === 'string' ? await preprocessImageForOcr(source) : source;
                const res = await Tesseract.recognize(ocrInput, 'eng', {
                    logger: m => {
                        if (m.status === 'recognizing text' && typeof onProgress === 'function') {
                            onProgress(Math.round((m.progress || 0) * 100));
                        }
                    }
                });
                return res?.data?.text || '';
            }
            if (/pdf/i.test(fileType) || /\.pdf$/i.test(fileName)) {
                if (typeof pdfjsLib !== 'undefined') {
                    const buf = await source.arrayBuffer();
                    const pdf = await pdfjsLib.getDocument({ data: buf }).promise;
                    let fullText = '';
                    const maxPages = Math.min(pdf.numPages, 2);
                    for (let p = 1; p <= maxPages; p++) {
                        const page = await pdf.getPage(p);
                        const tc = await page.getTextContent();
                        const pageTxt = tc.items.map(it => it.str).join(' ');
                        if (pageTxt.trim().length > 30) {
                            fullText += pageTxt + '\n';
                        } else if (typeof Tesseract !== 'undefined') {
                            const vp = page.getViewport({ scale: 2.0 });
                            const canvas = document.createElement('canvas');
                            canvas.width = vp.width;
                            canvas.height = vp.height;
                            await page.render({ canvasContext: canvas.getContext('2d'), viewport: vp }).promise;
                            const res = await Tesseract.recognize(canvas, 'eng');
                            fullText += (res?.data?.text || '') + '\n';
                        }
                    }
                    return fullText;
                }
            }
            return '';
        }

        async function runLogicOcrForProject(pCode, source, fileType, fileName, uploadToken) {
            const pObj = PROJECTS.find(p => p.code === pCode) || { code: pCode, name: pCode };
            const entry = projectLogicMaster[pCode];
            if (!entry || entry.uploadToken !== uploadToken) return;
            entry.uraian = `⏳ Sedang membaca gambar Quotation & Terms & Conditions "${fileName}" (OCR 0%)...`;
            entry.rules = [];
            renderLogicMasterTable();
            try {
                const text = await extractTextFromQuotationFile(source, fileType, fileName, pct => {
                    if (entry.uploadToken !== uploadToken) return;
                    entry.uraian = `⏳ Sedang membaca gambar Quotation & Terms & Conditions "${fileName}" (OCR ${pct}%)...`;
                    const ta = document.getElementById(`logicUraian_${pCode}`);
                    if (ta) ta.value = entry.uraian;
                });
                if (entry.uploadToken !== uploadToken) return;
                entry.uraian = buildUraianFromOcrText(pObj, fileName, text);
                syncLogicChecklistFromUraian(pCode);
                renderLogicMasterTable();
                showToast(`OCR selesai! Uraian Logic & Checklist [${pCode}] siap dipilih.`);
            } catch (err) {
                if (entry.uploadToken !== uploadToken) return;
                entry.uraian = `Gagal membaca gambar otomatis (${err?.message || 'OCR error'}). Silakan ketik/edit manual Uraian Logic untuk "${fileName}".`;
                entry.rules = [];
                renderLogicMasterTable();
                showToast('Gagal membaca OCR gambar, silakan isi manual.');
            }
        }

        function parseRulesFromUraian(uraianText) {
            const lines = String(uraianText || '').split(/\r?\n/).filter(l => /^\s*\d+\./.test(l));
            const parsed = [];
            lines.forEach((line, idx) => {
                const numMatch = line.match(/^\s*(\d+)\./);
                const lineNo = numMatch ? Number(numMatch[1]) : (idx + 1);
                const clean = line.replace(/^\s*\d+\.\s*/, '');
                const parts = clean.split('|').map(s => s.trim());
                const itemName = parts[0] || 'Item Quotation';
                const isTerm = /^\[T&C\]/i.test(itemName);
                if (isTerm) {
                    parsed.push({
                        lineNo,
                        item: itemName,
                        category: 't&c',
                        categorySource: 'auto',
                        unitPrice: 0,
                        qty: 0,
                        rawCount: 0,
                        detectedMin: 0,
                        isAuto: false,
                        isTerm: true,
                        selected: true
                    });
                    return;
                }
                const catPart = (parts.find(p => /^Category:/i.test(p)) || '').toLowerCase();
                let category = detectWabaCategoryFromText(itemName) || 'manual';
                if (catPart.includes('marketing')) category = 'marketing';
                else if (catPart.includes('utility')) category = 'utility';
                else if (catPart.includes('authentication')) category = 'authentication';
                else if (catPart.includes('service')) category = 'service';
                else if (catPart.includes('manual')) category = 'manual';

                const pricePart = parts.find(p => /^Unit Price:/i.test(p)) || '';
                const pm = pricePart.match(/-?\s*(?:Rp)?\s*([\d.,]+)/i);
                let unitPrice = 0;
                if (pm) {
                    const rawNum = Number(pm[1].replace(/[.,]/g, '')) || 0;
                    unitPrice = /-/.test(pricePart) ? -rawNum : rawNum;
                }
                const minPart = parts.find(p => /^Min\s*Qty:/i.test(p)) || '';
                const mm = minPart.match(/([\d.,]+)/);
                const parsedMinQty = mm ? (Number(mm[1].replace(/[.,]/g, '')) || 0) : detectWabaMinQtyFromText(itemName);

                const qtyPart = parts.find(p => /^Qty:/i.test(p)) || '';
                const qm = qtyPart.match(/([\d.,]+)/);
                const initQty = parsedMinQty > 0 ? parsedMinQty : (qm ? (Number(qm[1].replace(/[.,]/g, '')) || 0) : (category === 'manual' ? 1 : 0));

                parsed.push({
                    lineNo,
                    item: itemName,
                    category,
                    categorySource: catPart ? 'manual' : (detectWabaCategoryFromText(itemName) ? 'auto' : 'manual'),
                    unitPrice,
                    qty: initQty,
                    rawCount: 0,
                    detectedMin: parsedMinQty,
                    isAuto: category !== 'manual',
                    isTerm: false,
                    selected: true
                });
            });
            return parsed;
        }

        function syncLogicChecklistFromUraian(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            const prevSelectedMap = {};
            (entry.rules || []).forEach(r => {
                prevSelectedMap[String(r.item || '').toLowerCase()] = r.selected !== false;
            });
            const parsed = parseRulesFromUraian(entry.uraian);
            parsed.forEach(r => {
                const key = String(r.item || '').toLowerCase();
                r.selected = Object.prototype.hasOwnProperty.call(prevSelectedMap, key) ? prevSelectedMap[key] : true;
            });
            entry.rules = parsed;
            const box = document.getElementById(`logicChecklist_${pCode}`);
            if (box) box.innerHTML = buildLogicChecklistHtml(pCode, entry);
        }

        function toggleLogicRuleByIndex(pCode, idx, checked) {
            const entry = projectLogicMaster[pCode];
            if (!entry || !entry.rules || !entry.rules[idx]) return;
            entry.rules[idx].selected = !!checked;
            const box = document.getElementById(`logicUraianBox_${pCode}`);
            if (box) box.innerHTML = buildLogicUraianInlineHtml(pCode, entry);
        }

        function toggleAllLogicRules(pCode, checked) {
            const entry = projectLogicMaster[pCode];
            if (!entry || !entry.rules) return;
            entry.rules.forEach(r => { r.selected = !!checked; });
            const box = document.getElementById(`logicUraianBox_${pCode}`);
            if (box) box.innerHTML = buildLogicUraianInlineHtml(pCode, entry);
        }

        function updateLogicRuleField(pCode, idx, field, val) {
            const entry = projectLogicMaster[pCode];
            if (!entry || !entry.rules || !entry.rules[idx]) return;
            const r = entry.rules[idx];
            if (field === 'item') {
                r.item = val;
                const autoCat = detectWabaCategoryFromText(val);
                if (autoCat && !r.isTerm) {
                    r.category = autoCat;
                    r.isAuto = true;
                }
                const autoMin = detectWabaMinQtyFromText(val);
                if (autoMin > 0 && !r.isTerm) {
                    r.detectedMin = autoMin;
                    r.qty = autoMin;
                }
            } else if (field === 'category') {
                r.category = val;
                r.isTerm = (val === 't&c');
                r.isAuto = (val !== 'manual' && val !== 't&c');
                r.categorySource = 'manual';
                const box = document.getElementById(`logicUraianBox_${pCode}`);
                if (box) box.innerHTML = buildLogicUraianInlineHtml(pCode, entry);
            } else if (field === 'unitPrice') {
                r.unitPrice = Number(val) || 0;
            } else if (field === 'qtyOrMin') {
                const n = Number(val) || 0;
                if (r.isAuto) {
                    r.detectedMin = n;
                    r.qty = n;
                } else {
                    r.qty = n;
                    r.detectedMin = 0;
                }
            }
        }

        function deleteLogicRuleLine(pCode, idx) {
            const entry = projectLogicMaster[pCode];
            if (!entry || !entry.rules) return;
            entry.rules.splice(idx, 1);
            const box = document.getElementById(`logicUraianBox_${pCode}`);
            if (box) box.innerHTML = buildLogicUraianInlineHtml(pCode, entry);
        }

        function openLogicImageZoom(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry || !entry.fileUrl) return;
            const tEl = document.getElementById('logicZoomTitle');
            const imgEl = document.getElementById('logicZoomImg');
            if (tEl) tEl.textContent = `Preview Quotation [${pCode}] — ${entry.fileName || 'Gambar'}`;
            if (imgEl) imgEl.src = entry.fileUrl;
            const mEl = document.getElementById('logicImageZoomModal');
            if (mEl && typeof bootstrap !== 'undefined') bootstrap.Modal.getOrCreateInstance(mEl).show();
        }

        function applyWabaTemplateToLogic(pCode) {
            const entry = projectLogicMaster[pCode] || (projectLogicMaster[pCode] = { fileName: '', fileUrl: '', uraian: '', validation: '', backendSyncedAt: '', rules: [] });
            entry.rules = [
                { item: 'Setup & Integration WABA (OTC)', category: 'manual', categorySource: 'manual', unitPrice: 7500000, qty: 1, rawCount: 0, detectedMin: 0, isAuto: false, isTerm: false, selected: true },
                { item: 'Discount', category: 'manual', categorySource: 'manual', unitPrice: -1000000, qty: 1, rawCount: 0, detectedMin: 0, isAuto: false, isTerm: false, selected: true },
                { item: 'Monthly Dedicated Server cost', category: 'manual', categorySource: 'manual', unitPrice: 1750000, qty: 1, rawCount: 0, detectedMin: 0, isAuto: false, isTerm: false, selected: true },
                { item: 'WhatsApp - Marketing / delivered message (minimum 1000 traffic)', category: 'marketing', categorySource: 'auto', unitPrice: 800, qty: 1000, rawCount: 0, detectedMin: 1000, isAuto: true, isTerm: false, selected: true },
                { item: 'WhatsApp Utility / delivered message (minimum 1000 traffic)', category: 'utility', categorySource: 'auto', unitPrice: 500, qty: 1000, rawCount: 0, detectedMin: 1000, isAuto: true, isTerm: false, selected: true },
                { item: 'WhatsApp Authentication / delivered message', category: 'authentication', categorySource: 'auto', unitPrice: 500, qty: 0, rawCount: 0, detectedMin: 0, isAuto: true, isTerm: false, selected: true },
                { item: 'WhatsApp Service Inbound (minimum 1000 traffic)', category: 'service', categorySource: 'auto', unitPrice: 50, qty: 1000, rawCount: 0, detectedMin: 1000, isAuto: true, isTerm: false, selected: true },
                { item: '[T&C] Price is excluded of VAT (PPN) 11%', category: 't&c', categorySource: 'manual', unitPrice: 0, qty: 0, rawCount: 0, detectedMin: 0, isAuto: false, isTerm: true, selected: true }
            ];
            renderLogicMasterTable();
            showToast(`Template WABA dimuat untuk [${pCode}]. Sesuaikan angka dengan gambar lalu klik YES.`);
        }

        function addLogicUraianRuleLine(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            if (!entry.rules) entry.rules = [];
            entry.rules.push({ item: '', category: 'manual', categorySource: 'manual', unitPrice: 0, qty: 1, rawCount: 0, detectedMin: 0, isAuto: false, isTerm: false, selected: true });
            renderLogicMasterTable();
        }

        function addLogicTermLine(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            if (!entry.rules) entry.rules = [];
            entry.rules.push({ item: '[T&C] ', category: 't&c', categorySource: 'manual', unitPrice: 0, qty: 0, rawCount: 0, detectedMin: 0, isAuto: false, isTerm: true, selected: true });
            renderLogicMasterTable();
        }

        function rescanLogicOcr(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            const uploadToken = Date.now() + Math.random();
            entry.uploadToken = uploadToken;
            if (entry.fileUrl) {
                runLogicOcrForProject(pCode, entry.fileUrl, 'image/png', entry.fileName || 'Quotation.png', uploadToken);
            } else if (entry._lastFile) {
                runLogicOcrForProject(pCode, entry._lastFile, entry._lastFile.type, entry._lastFile.name, uploadToken);
            } else {
                showToast('Upload gambar/PDF Quotation terlebih dahulu untuk Scan OCR');
            }
        }

        function buildLogicUraianInlineHtml(pCode, entry) {
            const rules = entry.rules || [];
            const isLoading = /^⏳/.test(String(entry.uraian || '').trim());
            const selectedCount = rules.filter(r => r.selected !== false).length;
            const allChecked = rules.length > 0 && selectedCount === rules.length;
            const hasFile = !!(entry.fileUrl || entry._lastFile);

            const toolbarHtml = `
                <div class="d-flex justify-content-between align-items-center flex-wrap gap-1 px-2 py-1 border-bottom" style="background:#F8FAFC; font-size:11px;">
                    <div class="d-flex align-items-center gap-2">
                        ${rules.length ? `
                            <label class="d-flex align-items-center gap-1 fw-bold text-dark mb-0" style="cursor:pointer;">
                                <input type="checkbox" ${allChecked ? 'checked' : ''} onchange="toggleAllLogicRules('${pCode}', this.checked)">
                                <span>Pilih (${selectedCount}/${rules.length})</span>
                            </label>
                        ` : `<span class="text-muted fw-semibold" style="font-size:10.5px;">Tabel Aturan Quotation:</span>`}
                    </div>
                    <div class="d-flex align-items-center gap-1 flex-wrap">
                        <button type="button" class="btn btn-sm btn-outline-success" style="font-size:10px; padding:1px 7px;" onclick="applyWabaTemplateToLogic('${pCode}')" title="Isi kerangka standar Quotation WABA agar tinggal sesuaikan nominal">
                            <i class="bi bi-magic me-1"></i>Pakai Template WABA
                        </button>
                        <button type="button" class="btn btn-sm btn-outline-secondary" style="font-size:10px; padding:1px 7px;" onclick="addLogicUraianRuleLine('${pCode}')" title="Tambah baris item">
                            <i class="bi bi-plus-lg me-1"></i>Item
                        </button>
                        <button type="button" class="btn btn-sm btn-outline-warning text-dark" style="font-size:10px; padding:1px 7px;" onclick="addLogicTermLine('${pCode}')" title="Tambah baris Terms &amp; Conditions">
                            <i class="bi bi-plus-lg me-1"></i>T&amp;C
                        </button>
                        ${hasFile ? `
                            <button type="button" class="btn btn-sm btn-outline-primary" style="font-size:10px; padding:1px 7px;" onclick="rescanLogicOcr('${pCode}')" title="Tarik draft otomatis dari gambar dengan OCR">
                                <i class="bi bi-upc-scan me-1"></i>Scan OCR
                            </button>
                        ` : ''}
                    </div>
                </div>
            `;

            if (isLoading) {
                return `
                    <div style="border:1px solid #E2E8F0; border-radius:6px; background:#FFFFFF; overflow:hidden; min-width:520px;">
                        ${toolbarHtml}
                        <div class="p-4 text-center text-muted" style="font-size:12px;">${String(entry.uraian).replace(/</g, '&lt;')}</div>
                    </div>
                `;
            }

            if (!rules.length) {
                return `
                    <div style="border:1px solid #E2E8F0; border-radius:6px; background:#FFFFFF; overflow:hidden; min-width:520px;">
                        ${toolbarHtml}
                        <div class="p-3 text-center text-muted" style="font-size:11.5px;">
                            Upload gambar Quotation sebagai acuan di sebelah kiri, lalu klik <strong>Pakai Template WABA</strong> atau <strong>+ Item</strong> untuk mengisi tabel aturan.
                        </div>
                    </div>
                `;
            }

            const catOpts = getWabaDynamicCategories(true).map(o => ({ val: o.value, lbl: o.label }));

            const rowsHtml = rules.map((r, ri) => {
                const isChk = r.selected !== false;
                const isTerm = r.isTerm || r.category === 't&c';
                const qtyVal = r.isAuto ? (Number(r.detectedMin) || 0) : (Number(r.qty) || 0);
                const qtyLabel = isTerm ? '' : (r.isAuto ? (qtyVal > 0 ? 'Min' : 'As usage') : 'Qty');
                return `
                    <tr style="background:${isChk ? (isTerm ? '#FFFBEB' : '#FFFFFF') : '#F8FAFC'}; opacity:${isChk ? '1' : '0.6'};">
                        <td class="text-center" style="width:30px;">
                            <input type="checkbox" ${isChk ? 'checked' : ''} onchange="toggleLogicRuleByIndex('${pCode}', ${ri}, this.checked)">
                        </td>
                        <td class="excel-rownum" style="width:30px;">${ri + 1}</td>
                        <td>
                            <input type="text" class="excel-cell-input fw-semibold" style="min-width:190px; font-size:11px; height:26px;" value="${String(r.item || '').replace(/"/g, '&quot;')}" placeholder="${isTerm ? 'Isi Terms & Conditions...' : 'Nama item Quotation...'}" oninput="updateLogicRuleField('${pCode}', ${ri}, 'item', this.value)">
                        </td>
                        <td style="width:92px;">
                            <select class="excel-cell-input" style="font-size:11px; height:26px; padding:2px 4px; color:${isTerm ? '#B45309' : (r.category === 'manual' ? '#475569' : '#0F766E')}; font-weight:600;" onchange="updateLogicRuleField('${pCode}', ${ri}, 'category', this.value)">
                                ${catOpts.map(o => `<option value="${o.val}" ${(r.category || 'manual') === o.val ? 'selected' : ''}>${o.lbl}</option>`).join('')}
                            </select>
                        </td>
                        <td style="width:95px;">
                            ${isTerm ? `<div class="text-center text-muted" style="font-size:11px;">&mdash;</div>` : `<input type="number" step="any" class="excel-cell-input num" style="font-size:11px; height:26px;" value="${r.unitPrice || 0}" oninput="updateLogicRuleField('${pCode}', ${ri}, 'unitPrice', this.value)">`}
                        </td>
                        <td style="width:92px;">
                            ${isTerm ? `<div class="text-center text-muted" style="font-size:11px;">&mdash;</div>` : `
                                <div class="d-flex align-items-center gap-1 pe-1">
                                    <span class="text-muted" style="font-size:9.5px; white-space:nowrap; padding-left:4px;">${qtyLabel}</span>
                                    <input type="number" step="any" class="excel-cell-input num" style="font-size:11px; height:26px; padding:2px 4px;" value="${qtyVal}" oninput="updateLogicRuleField('${pCode}', ${ri}, 'qtyOrMin', this.value)" title="Isi 0 untuk Charge as usage">
                                </div>
                            `}
                        </td>
                        <td class="text-center" style="width:32px;">
                            <button type="button" class="btn-preview text-danger border-0" style="height:24px; padding:0 4px; font-size:11px; background:transparent;" onclick="deleteLogicRuleLine('${pCode}', ${ri})" title="Hapus baris">
                                <i class="bi bi-trash"></i>
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            return `
                <div style="border:1px solid #CBD5E1; border-radius:6px; background:#FFFFFF; overflow:hidden; min-width:540px;">
                    ${toolbarHtml}
                    <div style="max-height:260px; overflow:auto;">
                        <table class="excel-grid-table" style="font-size:11px;">
                            <thead>
                                <tr>
                                    <th style="width:30px;">&#10003;</th>
                                    <th style="width:30px;">No</th>
                                    <th style="text-align:left;">Item Quotation / T&amp;C</th>
                                    <th style="width:92px;">Category</th>
                                    <th style="width:95px;">Unit Price</th>
                                    <th style="width:92px;">Min / Qty</th>
                                    <th style="width:32px;"></th>
                                </tr>
                            </thead>
                            <tbody>${rowsHtml}</tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        function handleLogicQuotationUpload(pCode, input) {
            if (!input.files || !input.files[0]) return;
            const file = input.files[0];
            const uploadToken = Date.now() + Math.random();
            const entry = projectLogicMaster[pCode] || (projectLogicMaster[pCode] = { fileName: '', fileUrl: '', uraian: '', validation: '', backendSyncedAt: '', rules: [] });
            entry.uploadToken = uploadToken;
            entry._lastFile = file;
            entry.fileName = file.name;
            entry.fileUrl = '';
            entry.uraian = '';
            entry.validation = '';
            entry.backendSyncedAt = '';
            renderLogicMasterTable();

            if (/^image\//i.test(file.type)) {
                const reader = new FileReader();
                reader.onload = ev => {
                    if (entry.uploadToken !== uploadToken) return;
                    entry.fileUrl = ev.target.result;
                    renderLogicMasterTable();
                };
                reader.readAsDataURL(file);
            }
            showToast(`Gambar "${file.name}" di-upload sebagai acuan [${pCode}]. Gunakan "Pakai Template WABA" atau "+ Item" untuk mengisi tabel.`);
            input.value = '';
        }

        function validateProjectLogic(pCode, decision) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            if (decision === 'YES' && (!entry.rules || !entry.rules.length)) {
                showToast('Isi tabel aturan Quotation terlebih dahulu (klik "Pakai Template WABA" atau "+ Item") sebelum klik YES');
                return;
            }
            entry.validation = decision;
            if (decision === 'YES') {
                const selectedRules = (entry.rules || []).filter(r => r.selected !== false);
                if (!selectedRules.length) {
                    entry.validation = '';
                    showToast('Pilih minimal 1 baris pada tabel sebelum klik YES!');
                    renderLogicMasterTable();
                    return;
                }
                const nowStr = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
                entry.backendSyncedAt = `Synced @ ${nowStr}`;
                entry.syncedRuleCount = selectedRules.length;
                const itemOnlyRules = selectedRules.filter(r => !r.isTerm && r.category !== 't&c');
                entry.activeTerms = selectedRules.filter(r => r.isTerm || r.category === 't&c').map(r => r.item);
                const activeProject = PROJECTS[state.projectIndex];
                if (activeProject && activeProject.code === pCode && itemOnlyRules.length) {
                    if (!entry.prevWabaRows) entry.prevWabaRows = wabaQuoteRows.map(r => ({ ...r }));
                    wabaQuoteRows = itemOnlyRules.map(r => ({ ...r }));
                    syncWabaQtyFromRaw();
                    renderWabaTable();
                    if (typeof renderRevenueTable === 'function') renderRevenueTable();
                }
                showToast(`Validasi YES: ${selectedRules.length} poin logic & T&C [${pCode}] langsung di-push ke Backend & Input Data!`);
            } else {
                entry.backendSyncedAt = 'Hold (Rejected)';
                showToast(`Validasi NO: Logic [${pCode}] ditahan, silakan revisi tabel aturan.`);
            }
            renderLogicMasterTable();
        }

        function clearLogicUpload(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            entry.fileName = '';
            entry.fileUrl = '';
            const inp = document.getElementById(`logicFile_${pCode}`);
            if (inp) inp.value = '';
            renderLogicMasterTable();
            showToast(`File upload Quotation untuk [${pCode}] dihapus.`);
        }

        function cancelProjectBackendLogic(pCode) {
            const entry = projectLogicMaster[pCode];
            if (!entry) return;
            entry.validation = '';
            entry.backendSyncedAt = 'Dibatalkan dari Backend';
            entry.syncedRuleCount = 0;
            entry.activeTerms = [];
            const activeProject = PROJECTS[state.projectIndex];
            if (activeProject && activeProject.code === pCode) {
                wabaQuoteRows = Array.isArray(entry.prevWabaRows) ? entry.prevWabaRows.map(r => ({ ...r })) : [];
                delete entry.prevWabaRows;
                syncWabaQtyFromRaw();
                renderWabaTable();
            }
            renderLogicMasterTable();
            showToast(`Logic [${pCode}] berhasil dibatalkan & dicabut dari Backend / Input Data!`);
        }

        function clearLogicRowData(pCode) {
            const prevEntry = projectLogicMaster[pCode] || {};
            const isRunningInBackend = prevEntry.validation === 'YES';
            projectLogicMaster[pCode] = {
                fileName: '',
                fileUrl: '',
                uraian: '',
                rules: [],
                validation: isRunningInBackend ? 'YES' : '',
                backendSyncedAt: isRunningInBackend ? (prevEntry.backendSyncedAt || 'Active') : '',
                syncedRuleCount: isRunningInBackend ? (prevEntry.syncedRuleCount || 0) : 0,
                activeTerms: isRunningInBackend ? (prevEntry.activeTerms || []) : [],
                prevWabaRows: isRunningInBackend ? prevEntry.prevWabaRows : undefined
            };
            const inp = document.getElementById(`logicFile_${pCode}`);
            if (inp) inp.value = '';
            renderLogicMasterTable();
            showToast(isRunningInBackend
                ? `Upload & Uraian [${pCode}] dihapus. Status Backend tetap berjalan hingga klik "Batalkan Backend".`
                : `Seluruh data logic [${pCode}] berhasil dihapus/reset.`);
        }

        function renderLogicMasterTable() {
            const tbody = document.getElementById('logicMasterBody');
            if (!tbody) return;
            let activeCount = 0;
            tbody.innerHTML = PROJECTS.map(p => {
                const entry = projectLogicMaster[p.code] || { fileName: '', fileUrl: '', uraian: '', validation: '', backendSyncedAt: '', rules: [] };
                if (entry.validation === 'YES') activeCount++;
                const isYes = entry.validation === 'YES';
                const isNo = entry.validation === 'NO';
                const activeRuleCount = entry.syncedRuleCount || (entry.rules || []).filter(r => r.selected !== false).length;
                const processHtml = isYes
                    ? `<div class="status-badge status-approved mb-1"><i class="bi bi-check-circle-fill me-1"></i>RUN TO BACKEND</div><div style="font-size:10.5px; color:#0F766E; font-weight:600;">${entry.backendSyncedAt || 'Active'} (${activeRuleCount} rules)</div><button type="button" class="btn btn-sm btn-outline-danger mt-2" style="font-size:10.5px; padding:2px 8px;" onclick="cancelProjectBackendLogic('${p.code}')" title="Cabut/batalkan logic yang sudah berjalan di Backend &amp; Input Data"><i class="bi bi-stop-circle me-1"></i>Batalkan Backend</button>`
                    : (isNo
                        ? `<div class="status-badge" style="background:#FEE2E2; color:#B91C1C;"><i class="bi bi-x-circle-fill me-1"></i>HOLD / REVISI</div>`
                        : (entry.backendSyncedAt === 'Dibatalkan dari Backend'
                            ? `<div class="status-badge" style="background:#FEF3C7; color:#92400E;"><i class="bi bi-slash-circle me-1"></i>Dibatalkan dari Backend</div>`
                            : `<div class="status-badge status-draft">Menunggu Validasi</div>`));

                return `
                    <tr>
                        <td style="vertical-align: top; padding: 10px 12px;">
                            <div class="fw-bold text-dark" style="font-size:12.5px;">[${p.code}]</div>
                            <div class="text-muted" style="font-size:11.5px;">${p.name}</div>
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center;">
                            <input type="file" id="logicFile_${p.code}" accept="image/*,.pdf" style="display:none;" onchange="handleLogicQuotationUpload('${p.code}', this)">
                            <button type="button" class="btn-outline-soft w-100 mb-1" style="height:30px; font-size:11.5px;" onclick="document.getElementById('logicFile_${p.code}').click()">
                                <i class="bi bi-upload me-1"></i>Upload Quotation
                            </button>
                            ${entry.fileName ? `
                                <div style="font-size:10.5px; color:#0F766E; word-break:break-word;"><i class="bi bi-file-earmark-image me-1"></i>${entry.fileName}</div>
                                <button type="button" class="btn btn-sm btn-outline-danger mt-1" style="font-size:10px; padding:1px 8px;" onclick="clearLogicUpload('${p.code}')">
                                    <i class="bi bi-x-circle me-1"></i>Hapus Upload
                                </button>
                            ` : `<div class="text-muted" style="font-size:10.5px;">Belum ada file</div>`}
                            ${entry.fileUrl ? `
                                <div class="mt-2">
                                    <img src="${entry.fileUrl}" alt="Preview" onclick="openLogicImageZoom('${p.code}')" title="Klik untuk memperbesar gambar" style="cursor:zoom-in; max-width:100%; max-height:76px; border-radius:6px; border:1px solid #CBD5E1; object-fit:cover;">
                                    <div>
                                        <button type="button" class="btn btn-sm btn-link p-0 text-decoration-none" style="font-size:10.5px; color:#0F766E;" onclick="openLogicImageZoom('${p.code}')">
                                            <i class="bi bi-zoom-in me-1"></i>Perbesar Gambar
                                        </button>
                                    </div>
                                </div>
                            ` : ''}
                        </td>
                        <td style="vertical-align: top; padding: 8px;">
                            <div id="logicUraianBox_${p.code}">${buildLogicUraianInlineHtml(p.code, entry)}</div>
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center;">
                            <div class="d-flex gap-1 justify-content-center">
                                <button type="button" class="btn btn-sm ${isYes ? 'btn-success' : 'btn-outline-success'}" style="font-size:11px; font-weight:700; min-width:56px;" onclick="validateProjectLogic('${p.code}', 'YES')">YES</button>
                                <button type="button" class="btn btn-sm ${isNo ? 'btn-danger' : 'btn-outline-danger'}" style="font-size:11px; font-weight:700; min-width:56px;" onclick="validateProjectLogic('${p.code}', 'NO')">NO</button>
                            </div>
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center; background: ${isYes ? '#F0FDF4' : '#FFFBEB'};">
                            ${processHtml}
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center;">
                            <button type="button" class="btn btn-sm btn-outline-danger" style="font-size:11px; white-space:nowrap;" onclick="clearLogicRowData('${p.code}')" title="Hapus seluruh data &amp; upload baris ini">
                                <i class="bi bi-trash me-1"></i>Hapus Data
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            const cntBadge = document.getElementById('logicActiveCountBadge');
            if (cntBadge) cntBadge.textContent = `${activeCount} aktif di Backend`;
            const rowBadge = document.getElementById('logicRowCountBadge');
            if (rowBadge) rowBadge.textContent = `${PROJECTS.length} projects`;
        }

        function onSupportProjectChange() {
            const pCode = document.getElementById('supProjectSelect')?.value || PROJECTS[0].code;
            const svcs = getProjectServices(pCode);
            supSelectedServiceId = svcs[0].id;
            renderSupportMasterTable();
        }

        function onSupportServiceChange(svcId) {
            supSelectedServiceId = svcId;
            renderSupportMasterTable();
        }

        function addSupportBakService() {
            const pCode = document.getElementById('supProjectSelect')?.value || PROJECTS[0].code;
            const svcs = getProjectServices(pCode);
            const nextNo = svcs.length + 1;
            const newId = 'svc-' + Date.now();
            svcs.push({ id: newId, name: `Type of Service ${nextNo} (BAK ${nextNo})`, supportFiles: ['Database HC'] });
            supSelectedServiceId = newId;
            if (PROJECTS[state.projectIndex].code === pCode) {
                activeServiceId = newId;
                revenueServiceFilter = newId;
                renderInputSubTabBar();
                if (typeof renderLinesTable === 'function') renderLinesTable();
            }
            renderSupportMasterTable();
            showToast(`File BAK baru (${svcs[svcs.length - 1].name}) ditambahkan!`);
        }

        function renameActiveSupportService(newName) {
            const pCode = document.getElementById('supProjectSelect')?.value || PROJECTS[0].code;
            const svcs = getProjectServices(pCode);
            const svc = svcs.find(s => s.id === supSelectedServiceId) || svcs[0];
            if (!svc) return;
            svc.name = newName;
            const sel = document.getElementById('supServiceSelect');
            if (sel && sel.options[sel.selectedIndex]) {
                sel.options[sel.selectedIndex].text = `${newName || 'BAK'} (${svc.supportFiles.length} file)`;
            }
            if (PROJECTS[state.projectIndex].code === pCode) renderServiceSelectors();
        }

        function deleteActiveSupportService() {
            const pCode = document.getElementById('supProjectSelect')?.value || PROJECTS[0].code;
            const svcs = getProjectServices(pCode);
            if (svcs.length <= 1) {
                showToast('Minimal harus ada 1 Type of Service / File BAK per Project');
                return;
            }
            const idx = svcs.findIndex(s => s.id === supSelectedServiceId);
            if (idx >= 0) svcs.splice(idx, 1);
            supSelectedServiceId = svcs[0].id;
            if (PROJECTS[state.projectIndex].code === pCode) {
                activeServiceId = svcs[0].id;
                revenueServiceFilter = svcs[0].id;
                renderInputSubTabBar();
                if (typeof renderLinesTable === 'function') renderLinesTable();
            }
            renderSupportMasterTable();
            showToast('File BAK berhasil dihapus');
        }

        function renderSupportMasterTable() {
            const sel = document.getElementById('supProjectSelect');
            const svcSel = document.getElementById('supServiceSelect');
            const nameInp = document.getElementById('supServiceNameInput');
            const pillsEl = document.getElementById('supServicePills');
            const delBtn = document.getElementById('supBtnDeleteService');
            const tbody = document.getElementById('supportMasterBody');
            if (!sel || !tbody) return;
            const pCode = sel.value;
            const pObj = PROJECTS.find(p => p.code === pCode) || PROJECTS[0];
            const svcs = getProjectServices(pCode);
            if (!svcs.some(s => s.id === supSelectedServiceId)) supSelectedServiceId = svcs[0].id;
            const activeSvc = svcs.find(s => s.id === supSelectedServiceId) || svcs[0];
            const selectedList = activeSvc.supportFiles || [];

            if (svcSel) {
                svcSel.innerHTML = svcs.map(s => `<option value="${s.id}" ${s.id === activeSvc.id ? 'selected' : ''}>${s.name} (${s.supportFiles.length} file)</option>`).join('');
            }
            if (nameInp) nameInp.value = activeSvc.name;
            if (delBtn) delBtn.style.display = svcs.length > 1 ? 'inline-flex' : 'none';
            if (pillsEl) {
                pillsEl.innerHTML = svcs.map(s => `
                    <button type="button" class="nav-pill-btn ${s.id === activeSvc.id ? 'active' : ''}" style="padding: 4px 10px; font-size: 11px;" onclick="onSupportServiceChange('${s.id}')">
                        ${s.name} <span class="tab-badge">${s.supportFiles.length}</span>
                    </button>
                `).join('');
            }

            document.getElementById('supSelectedCountBadge').textContent = `${selectedList.length} aktif`;
            document.getElementById('supActiveProjectBadge').textContent = `[${pObj.code}] ${activeSvc.name}`;

            tbody.innerHTML = SUPPORT_FILE_MASTER.map((name, idx) => {
                const isChecked = selectedList.includes(name);
                const statusBadge = isChecked
                    ? `<span class="status-badge status-approved">Tampil di Input Data</span>`
                    : `<span class="status-badge status-draft">Tidak Tampil</span>`;
                const safeName = name.replace(/'/g, "\\'");

                return `
                    <tr>
                        <td class="text-muted">${idx + 1}</td>
                        <td class="fw-semibold text-dark">${name}</td>
                        <td>${statusBadge}</td>
                        <td class="text-center">
                            <input type="checkbox" class="form-check-input" style="cursor: pointer; width: 17px; height: 17px; margin: 0;" ${isChecked ? 'checked' : ''} onchange="toggleProjectSupportFile('${pCode}', '${safeName}', this.checked)">
                        </td>
                    </tr>
                `;
            }).join('');
        }

        function toggleProjectSupportFile(pCode, fileName, checked) {
            const svcs = getProjectServices(pCode);
            const activeSvc = svcs.find(s => s.id === supSelectedServiceId) || svcs[0];
            if (!activeSvc) return;
            const list = activeSvc.supportFiles;
            if (checked && !list.includes(fileName)) {
                list.push(fileName);
            } else if (!checked) {
                const idx = list.indexOf(fileName);
                if (idx >= 0) list.splice(idx, 1);
            }
            renderSupportMasterTable();
            if (PROJECTS[state.projectIndex].code === pCode) {
                activeServiceId = activeSvc.id;
                revenueServiceFilter = activeSvc.id;
                renderInputSubTabBar();
                if (typeof renderLinesTable === 'function') renderLinesTable();
            }
            showToast(checked ? `"${fileName}" diaktifkan untuk ${activeSvc.name}` : `"${fileName}" dinonaktifkan dari ${activeSvc.name}`);
        }

        /* =========================================================
           ACTIONS & MODALS
        ========================================================= */
        function openProjectSelector() {
            const group = document.getElementById('projectListGroup');
            group.innerHTML = PROJECTS.map((p, i) => `
                <button type="button" class="list-group-item list-group-item-action d-flex justify-content-between align-items-center py-3 ${i === state.projectIndex ? 'active' : ''}" onclick="selectProject(${i})" data-bs-dismiss="modal">
                    <div>
                        <div class="fw-bold">[${p.code}] ${p.name}</div>
                        <small class="${i === state.projectIndex ? 'text-white-50' : 'text-muted'}">Last Generated: ${p.generatedLabel}</small>
                    </div>
                    <span class="badge bg-light text-dark">${p.currency}</span>
                </button>
            `).join('');
            new bootstrap.Modal(document.getElementById('projectModal')).show();
        }

        function selectProject(i) {
            state.projectIndex = i;
            const p = PROJECTS[i];
            document.getElementById('activeProjectTitle').textContent = `[${p.code}] ${p.name}`;
            document.getElementById('generatedLatestLabel').textContent = p.generatedLabel;
            document.getElementById('historyCountNum').textContent = p.historyCount;
            document.getElementById('linesCurrencyBadge').textContent = p.currency;
            document.getElementById('inActiveProjectTitle').textContent = `[${p.code}] ${p.name}`;
            document.getElementById('inGeneratedLatestLabel').textContent = p.generatedLabel;
            document.getElementById('inHistoryCountNum').textContent = p.historyCount;
            const supSel = document.getElementById('supProjectSelect');
            if (supSel) supSel.value = p.code;
            const svcs = getProjectServices(p.code);
            activeServiceId = svcs[0].id;
            revenueServiceFilter = svcs[0].id;
            supSelectedServiceId = svcs[0].id;
            syncMetaFromCorrespondence(p.code);
            renderMetaFields();
            renderLinesTable();
            renderInputSubTabBar();
            renderSupportMasterTable();
        }

        function onPeriodChange() {
            state.year = document.getElementById('revYearSelect').value;
            state.month = document.getElementById('revMonthSelect').value;
            document.getElementById('inYearSelect').value = state.year;
            document.getElementById('inMonthSelect').value = state.month;
            showToast(`Periode diubah ke ${state.month} ${state.year}`);
        }

        function generateBakNow() {
            const p = PROJECTS[state.projectIndex];
            p.historyCount += 1;
            const seq = String(p.historyCount).padStart(3, '0');
            const monthNum = String(document.getElementById('revMonthSelect').selectedIndex + 1).padStart(2, '0');
            const bakNo = `BAK/TCI/${p.code}/${state.year}/${monthNum}-${seq}`;
            const totalAmt = state.lines.reduce((acc, r) => acc + (r.unitPrice * r.qty), 0);

            p.generatedLabel = `${state.month} ${state.year} (${p.historyCount})`;
            document.getElementById('generatedLatestLabel').textContent = p.generatedLabel;
            document.getElementById('historyCountNum').textContent = p.historyCount;
            document.getElementById('inGeneratedLatestLabel').textContent = p.generatedLabel;
            document.getElementById('inHistoryCountNum').textContent = p.historyCount;

            const activeSvc = getActiveServiceObj(p.code);
            const svcLabel = revenueServiceFilter === '__ALL__' ? `${p.name} (All Services)` : (activeSvc?.name || p.name);
            state.library.unshift({
                bakNo: bakNo,
                code: p.code,
                project: `${p.name} — ${svcLabel}`,
                period: `${state.month} ${state.year}`,
                year: state.year,
                amount: totalAmt,
                ppn: (state.meta.ppnPercent || '11') + '%',
                by: 'Ivan Rajendriya Ahmad',
                date: '03 Dec 2026',
                status: 'Generated'
            });
            document.getElementById('libraryCountBadge').textContent = state.library.length;
            showToast(`BAK ${bakNo} berhasil di-generate & disimpan ke Library BAK!`);
        }

        function openHistoryModal() {
            const p = PROJECTS[state.projectIndex];
            document.getElementById('histModalProj').textContent = `[${p.code}] ${p.name}`;
            const items = state.library.filter(x => x.code === p.code);
            document.getElementById('historyModalBody').innerHTML = (items.length ? items : state.library.slice(0, 2)).map((h, i) => `
                <tr>
                    <td>v${p.historyCount - i}</td>
                    <td>${h.period}</td>
                    <td class="font-monospace fw-semibold">${h.bakNo}</td>
                    <td class="td-actual">Rp ${fmtIdr(h.amount)}</td>
                    <td>${h.date}</td>
                    <td><button type="button" class="btn-preview" style="height:26px;font-size:11px;" onclick="openPreviewModal('${h.bakNo}')">Preview</button></td>
                </tr>
            `).join('');
            new bootstrap.Modal(document.getElementById('historyModal')).show();
        }

        function fmtIdrBak(num) {
            const val = Number(num) || 0;
            return val.toLocaleString('id-ID', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        }

        function openPreviewModal(bakNoOverride) {
            const p = PROJECTS[state.projectIndex];
            const lines = (typeof buildIntegratedRevenueLines === 'function' ? buildIntegratedRevenueLines() : state.lines) || [];
            const activeLines = lines.filter(r => {
                const act = r.actualOverride !== undefined ? r.actualOverride : ((Number(r.unitPrice) || 0) * (Number(r.qty) || 0));
                return (Number(r.qty) || 0) > 0 || (Number(r.unitPrice) || 0) > 0 || act > 0;
            });

            const subtotal = activeLines.reduce((acc, r) => {
                const act = r.actualOverride !== undefined ? r.actualOverride : ((Number(r.unitPrice) || 0) * (Number(r.qty) || 0));
                return acc + act;
            }, 0);
            const ppnPct = Number(state.meta.ppnPercent || 11);
            const ppnAmt = Math.round(subtotal * (ppnPct / 100));
            const grandTotal = subtotal + ppnAmt;

            const now = new Date();
            const monthsEn = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
            const dateStr = `${now.getDate()} ${monthsEn[now.getMonth()]} ${now.getFullYear()}`;
            const docNo = bakNoOverride || 'PREVIEW';
            const currCode = p.currency || 'IDR';
            const currPrefix = currCode === 'IDR' ? 'Rp ' : `${currCode} `;

            // Group rows by category preserving order
            const categories = [];
            const catMap = {};
            activeLines.forEach(r => {
                const cat = r.category || 'General';
                if (!catMap[cat]) {
                    catMap[cat] = [];
                    categories.push(cat);
                }
                catMap[cat].push(r);
            });

            const tableBodyHtml = categories.length === 0
                ? `<tr><td colspan="6" style="padding:14px 8px; text-align:center; color:#64748B;">Belum ada item revenue dengan nominal/qty &gt; 0.</td></tr>`
                : categories.map(cat => {
                    const catHeader = `
                        <tr style="background:#5B9BD5; color:#FFFFFF; font-weight:700;">
                            <td colspan="6" style="padding:4px 8px; border-top:1px solid #888; border-bottom:1px solid #888;">${cat}</td>
                        </tr>`;
                    const itemRows = catMap[cat].map((r, idx) => {
                        const act = r.actualOverride !== undefined ? r.actualOverride : ((Number(r.unitPrice) || 0) * (Number(r.qty) || 0));
                        const bg = idx % 2 === 1 ? '#F9FAFB' : '#FFFFFF';
                        return `
                            <tr style="background:${bg};">
                                <td style="padding:4px 8px; border-bottom:1px solid #E5E7EB;">${r.item}</td>
                                <td style="padding:4px 8px; text-align:right; border-bottom:1px solid #E5E7EB; white-space:nowrap;">${fmtIdrBak(r.unitPrice)}</td>
                                <td style="padding:4px 8px; text-align:right; border-bottom:1px solid #E5E7EB; white-space:nowrap;">${r.qty}</td>
                                <td style="padding:4px 8px; border-bottom:1px solid #E5E7EB; white-space:nowrap;">${r.unit || 'UNIT'}</td>
                                <td style="padding:4px 8px; text-align:right; border-bottom:1px solid #E5E7EB; white-space:nowrap;">${fmtIdrBak(act)}</td>
                                <td style="padding:4px 8px; border-bottom:1px solid #E5E7EB;">${r.notes || ''}</td>
                            </tr>`;
                    }).join('');
                    return catHeader + itemRows;
                }).join('');

            const custName = state.meta.customerLegalName || '(Customer name)';
            const custAddr = state.meta.customerAddress ? `<div style="font-weight:400; font-size:10.5px; color:#333; margin-top:2px;">${state.meta.customerAddress}</div>` : '';

            const transcosmosLogoSvg = `
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 210 54" style="width:175px; height:45px; display:block; margin-bottom:6px;">
                    <g transform="translate(2,4)">
                        <ellipse cx="23" cy="23" rx="19" ry="19" fill="none" stroke="#8C9196" stroke-width="1.3"/>
                        <ellipse cx="23" cy="23" rx="11" ry="19" fill="none" stroke="#8C9196" stroke-width="1"/>
                        <line x1="4" y1="23" x2="42" y2="23" stroke="#8C9196" stroke-width="1"/>
                        <path d="M6 15 Q23 18 40 15" fill="none" stroke="#8C9196" stroke-width="1"/>
                        <path d="M6 31 Q23 28 40 31" fill="none" stroke="#8C9196" stroke-width="1"/>
                        <path d="M2 27 C14 23, 28 15, 45 7 C31 18, 17 26, 2 31 Z" fill="#E60012"/>
                        <polygon points="15,14 17,18 21,18 18,20 19,24 15,21 11,24 12,20 9,18 13,18" fill="#E60012"/>
                    </g>
                    <text x="50" y="23" font-family="Arial, Helvetica, sans-serif" font-size="19" font-weight="700" fill="#222222" letter-spacing="-0.4">trans</text>
                    <text x="50" y="40" font-family="Arial, Helvetica, sans-serif" font-size="19" font-weight="700" fill="#222222" letter-spacing="-0.4">cosmos</text>
                    <text x="51" y="50" font-family="Arial, Helvetica, sans-serif" font-size="7.5" fill="#666666">people &amp; technology</text>
                </svg>`;

            document.getElementById('previewModalBody').innerHTML = `
                <div style="background:#FFFFFF; padding:32px 36px; border:1px solid #CBD5E1; font-family: Arial, Helvetica, sans-serif; color:#111111; max-width:920px; margin:0 auto;">
                    <!-- Top Header -->
                    <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:20px; margin-bottom:22px;">
                        <div style="font-size:10.5px; line-height:1.45; color:#333333;">
                            ${transcosmosLogoSvg}
                            <div>Inhealth Tower 7th Floor</div>
                            <div>Jalan. Prof Dr Satrio Kav E/IV/6</div>
                            <div>Mega Kuningan, Jakarta 12950</div>
                            <div>Phone: 021-2965-2345</div>
                            <div>Fax: 021-5799-1385</div>
                        </div>
                        <div style="text-align:left; min-width:300px; padding-top:6px;">
                            <div style="font-size:23px; font-weight:700; color:#111111; line-height:1.2;">Berita Acara Kerja (BAK)</div>
                            <div style="font-size:12px; color:#555555; margin-top:2px;">Proof Of Completed Work</div>
                        </div>
                    </div>

                    <!-- Customer Box & Document Meta -->
                    <div style="display:flex; justify-content:space-between; align-items:flex-start; gap:24px; margin-bottom:22px;">
                        <div style="width:48%; border:1px solid #6B7280; background:#FFFFFF;">
                            <div style="background:#0A1F44; color:#FFFFFF; font-weight:700; font-size:11px; padding:4px 8px; letter-spacing:0.3px;">CUSTOMER</div>
                            <div style="padding:7px 8px 10px 8px; font-size:11.5px; font-weight:700; color:#111111;">
                                ${custName}
                                ${custAddr}
                            </div>
                        </div>
                        <div style="width:40%; font-size:11.5px; line-height:1.75; color:#111111;">
                            <table style="width:100%; border-collapse:collapse;">
                                <tr>
                                    <td style="width:115px; color:#333;">Date</td>
                                    <td style="width:12px;">:</td>
                                    <td>${dateStr}</td>
                                </tr>
                                <tr>
                                    <td style="color:#333;">No</td>
                                    <td>:</td>
                                    <td>${docNo}</td>
                                </tr>
                                <tr>
                                    <td style="color:#333;">Currency Code</td>
                                    <td>:</td>
                                    <td>${currCode}</td>
                                </tr>
                                <tr>
                                    <td style="color:#333;">PO No</td>
                                    <td>:</td>
                                    <td>${state.meta.poNumber || ''}</td>
                                </tr>
                            </table>
                        </div>
                    </div>

                    <!-- Main Items Table -->
                    <table style="width:100%; border-collapse:collapse; border:1px solid #4B5563; font-size:11px; margin-bottom:16px;">
                        <thead>
                            <tr style="background:#808080; color:#FFFFFF; font-weight:700;">
                                <th style="padding:5px 8px; text-align:left; width:34%;">Item</th>
                                <th style="padding:5px 8px; text-align:right; width:15%;">Unit Price</th>
                                <th style="padding:5px 8px; text-align:right; width:8%;">Qty</th>
                                <th style="padding:5px 8px; text-align:left; width:9%;">Unit</th>
                                <th style="padding:5px 8px; text-align:right; width:18%;">Amount</th>
                                <th style="padding:5px 8px; text-align:left; width:16%;">Notes</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${tableBodyHtml}
                            <tr style="background:#FFFFFF;">
                                <td colspan="4" style="padding:5px 8px; text-align:right; font-weight:700; border-top:1px solid #9CA3AF;">Subtotal</td>
                                <td style="padding:5px 8px; text-align:right; font-weight:700; border-top:1px solid #9CA3AF; white-space:nowrap;">${currPrefix}${fmtIdrBak(subtotal)}</td>
                                <td style="border-top:1px solid #9CA3AF;"></td>
                            </tr>
                            <tr style="background:#FFD43B;">
                                <td colspan="4" style="padding:5px 8px; text-align:right; font-weight:700; border-top:1px solid #6B7280; border-bottom:1px solid #6B7280;">Grand Total All Cost</td>
                                <td style="padding:5px 8px; text-align:right; font-weight:700; border-top:1px solid #6B7280; border-bottom:1px solid #6B7280; white-space:nowrap;">${currPrefix}${fmtIdrBak(subtotal)}</td>
                                <td style="border-top:1px solid #6B7280; border-bottom:1px solid #6B7280;"></td>
                            </tr>
                            <tr style="background:#FFFFFF;">
                                <td colspan="4" style="padding:5px 8px; text-align:right;">PPN (${ppnPct}%)</td>
                                <td style="padding:5px 8px; text-align:right; white-space:nowrap;">${currPrefix}${fmtIdrBak(ppnAmt)}</td>
                                <td></td>
                            </tr>
                            <tr style="background:#D9D9D9;">
                                <td colspan="4" style="padding:5px 8px; text-align:right; font-weight:700; border-top:1px solid #4B5563; border-bottom:1px solid #4B5563;">Total Amount All Cost</td>
                                <td style="padding:5px 8px; text-align:right; font-weight:700; border-top:1px solid #4B5563; border-bottom:1px solid #4B5563; white-space:nowrap;">${currPrefix}${fmtIdrBak(grandTotal)}</td>
                                <td style="border-top:1px solid #4B5563; border-bottom:1px solid #4B5563;"></td>
                            </tr>
                        </tbody>
                    </table>

                    <!-- Note -->
                    <div style="font-size:11px; line-height:1.45; color:#111111; margin-bottom:52px;">
                        <div>Note:</div>
                        <div>This BAK will be used as a supporting document for TCID to issue out invoice.</div>
                    </div>

                    <!-- Signatures -->
                    <div style="display:flex; justify-content:space-between; gap:40px; font-size:11px; color:#111111;">
                        <div style="width:45%;">
                            <div>Customer Acceptance (sign below):</div>
                            <div style="font-weight:700; margin-top:2px;">${custName}</div>
                            <div style="height:64px;"></div>
                            <div style="border-top:1px solid #9CA3AF; padding-top:4px; width:92%;">
                                <div style="font-weight:700;">${state.meta.custPrintName || ''}</div>
                                ${state.meta.custTitle ? `<div style="color:#4B5563;">${state.meta.custTitle}</div>` : ''}
                            </div>
                        </div>
                        <div style="width:45%;">
                            <div>Submitted By:</div>
                            <div style="font-weight:700; margin-top:2px;">PT. Transcosmos Indonesia</div>
                            <div style="height:64px;"></div>
                            <div style="border-top:1px solid #9CA3AF; padding-top:4px; width:92%;">
                                <div style="font-weight:700;">${state.meta.subPrintName || ''}</div>
                                ${state.meta.subTitle ? `<div style="color:#4B5563;">${state.meta.subTitle}</div>` : ''}
                            </div>
                        </div>
                    </div>
                </div>
            `;
            new bootstrap.Modal(document.getElementById('previewModal')).show();
        }

        function openUploadModal() {
            new bootstrap.Modal(document.getElementById('uploadModal')).show();
        }

        function handleModalAttendance(input) {
            if (!input.files || !input.files[0]) return;
            const fileName = input.files[0].name;
            const statusHtml = `<span class="text-success fw-semibold"><i class="bi bi-check-circle-fill me-1"></i>${fileName}</span>`;
            document.getElementById('attendanceFileStatus').innerHTML = statusHtml;
            document.getElementById('inAttendanceFileStatus').innerHTML = statusHtml;
            bootstrap.Modal.getInstance(document.getElementById('uploadModal')).hide();
            showToast(`File "${fileName}" berhasil diunggah`);
        }

        function handleDropZoneDragOver(e, el) {
            e.preventDefault();
            e.stopPropagation();
            if (el) el.classList.add('dragover');
        }

        function handleDropZoneDragLeave(e, el) {
            e.preventDefault();
            e.stopPropagation();
            if (el) el.classList.remove('dragover');
        }

        function handleDropZoneDrop(e, el, handlerFn) {
            e.preventDefault();
            e.stopPropagation();
            if (el) el.classList.remove('dragover');
            if (e.dataTransfer && e.dataTransfer.files && e.dataTransfer.files.length) {
                handlerFn({ files: e.dataTransfer.files, value: '' });
            }
        }

        /* =========================================================
           NOTICE INVOICE TEMU (FORMAT MODEL INVOICE TEMU.XLSX)
        ========================================================= */
        let temuState = {
            metrics: [
                { position: 'Annotator(Non-Standard Group)', month: 'Aug-26', metric: 'Accuracy', performance: 0.873141, kpi: -0.153717, all: -0.153717 },
                { position: '', month: 'Aug-26', metric: 'Productivity', performance: 2516.94, kpi: 0, all: '' }
            ],
            annotator: { kpiRatio: 0.846283, pricePerHour: 4.39, effectiveHours: 7853.10 },
            tl: { kpiRatio: 0.846283, pricePerHour: 5.56, effectiveHours: 480 },
            deductions: [
                { name: 'Accuracy Deduction', qty: 0, amountPerCase: 0 },
                { name: 'Productivity Deduction', qty: 0, amountPerCase: 0 },
                { name: 'Attendance Deduction', qty: 0, amountPerCase: 0 },
                { name: 'Risk control deduction', qty: 0, amountPerCase: 0 }
            ],
            bank: {
                beneficiary: 'PT. Transcosmos Indonesia',
                bankName: '',
                accountNo: ''
            }
        };

        function fmtUsd(num) {
            return Number(num || 0).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
        }

        function renderTemuInvoice() {
            const metricsBody = document.getElementById('temuMetricsBody');
            if (!metricsBody) return;

            metricsBody.innerHTML = temuState.metrics.map((m, i) => `
                <tr>
                    <td><input type="text" class="excel-cell-input fw-semibold" value="${m.position}" oninput="temuState.metrics[${i}].position=this.value; updateTemuPreviewOnly()"></td>
                    <td><input type="text" class="excel-cell-input text-center" value="${m.month}" oninput="temuState.metrics[${i}].month=this.value; updateTemuPreviewOnly()"></td>
                    <td><input type="text" class="excel-cell-input" value="${m.metric}" oninput="temuState.metrics[${i}].metric=this.value; updateTemuPreviewOnly()"></td>
                    <td><input type="number" step="any" class="excel-cell-input num" value="${m.performance}" oninput="temuState.metrics[${i}].performance=Number(this.value)||0; updateTemuPreviewOnly()"></td>
                    <td><input type="number" step="any" class="excel-cell-input num" value="${m.kpi}" oninput="temuState.metrics[${i}].kpi=Number(this.value)||0; updateTemuPreviewOnly()"></td>
                    <td><input type="text" class="excel-cell-input num" value="${m.all}" oninput="temuState.metrics[${i}].all=this.value; updateTemuPreviewOnly()"></td>
                </tr>
            `).join('');

            const annAmt = temuState.annotator.kpiRatio * temuState.annotator.pricePerHour * temuState.annotator.effectiveHours;
            document.getElementById('temuAnnotatorBody').innerHTML = `
                <tr><td class="px-2 fw-semibold">KPI ratio</td><td><input type="number" step="any" class="excel-cell-input num" value="${temuState.annotator.kpiRatio}" oninput="temuState.annotator.kpiRatio=Number(this.value)||0; recalcTemuTotals()"></td></tr>
                <tr><td class="px-2 fw-semibold">Price Per FTE Per Hour</td><td><input type="number" step="any" class="excel-cell-input num" value="${temuState.annotator.pricePerHour}" oninput="temuState.annotator.pricePerHour=Number(this.value)||0; recalcTemuTotals()"></td></tr>
                <tr><td class="px-2 fw-semibold">Effective FTE Hours</td><td><input type="number" step="any" class="excel-cell-input num" value="${temuState.annotator.effectiveHours}" oninput="temuState.annotator.effectiveHours=Number(this.value)||0; recalcTemuTotals()"></td></tr>
                <tr style="background:#F0FDFA;"><td class="px-2 fw-bold text-dark">Amount (USD)</td><td class="text-end px-2 fw-bold" style="color:#0F766E;" id="temuAnnAmtCell">$${fmtUsd(annAmt)}</td></tr>
            `;

            const tlAmt = temuState.tl.kpiRatio * temuState.tl.pricePerHour * temuState.tl.effectiveHours;
            document.getElementById('temuTlBody').innerHTML = `
                <tr><td class="px-2 fw-semibold">KPI ratio</td><td><input type="number" step="any" class="excel-cell-input num" value="${temuState.tl.kpiRatio}" oninput="temuState.tl.kpiRatio=Number(this.value)||0; recalcTemuTotals()"></td></tr>
                <tr><td class="px-2 fw-semibold">Price Per FTE Per Hour</td><td><input type="number" step="any" class="excel-cell-input num" value="${temuState.tl.pricePerHour}" oninput="temuState.tl.pricePerHour=Number(this.value)||0; recalcTemuTotals()"></td></tr>
                <tr><td class="px-2 fw-semibold">Effective FTE Hours</td><td><input type="number" step="any" class="excel-cell-input num" value="${temuState.tl.effectiveHours}" oninput="temuState.tl.effectiveHours=Number(this.value)||0; recalcTemuTotals()"></td></tr>
                <tr style="background:#F0FDFA;"><td class="px-2 fw-bold text-dark">Amount (USD)</td><td class="text-end px-2 fw-bold" style="color:#0F766E;" id="temuTlAmtCell">$${fmtUsd(tlAmt)}</td></tr>
            `;

            document.getElementById('temuDeductionBody').innerHTML = temuState.deductions.map((d, i) => {
                const rowTotal = d.qty * d.amountPerCase;
                return `
                    <tr>
                        <td class="px-2 fw-semibold">${d.name}</td>
                        <td><input type="number" step="any" class="excel-cell-input num" value="${d.qty}" oninput="temuState.deductions[${i}].qty=Number(this.value)||0; recalcTemuTotals()"></td>
                        <td><input type="number" step="any" class="excel-cell-input num" value="${d.amountPerCase}" oninput="temuState.deductions[${i}].amountPerCase=Number(this.value)||0; recalcTemuTotals()"></td>
                        <td class="text-end px-2 fw-semibold" id="temuDedRow_${i}">$${fmtUsd(rowTotal)}</td>
                    </tr>
                `;
            }).join('');

            document.getElementById('temuBankBody').innerHTML = `
                <tr><td class="px-2 fw-semibold" style="width:160px;">收 款 单 位 (Beneficiary)</td><td><input type="text" class="excel-cell-input" value="${temuState.bank.beneficiary}" oninput="temuState.bank.beneficiary=this.value; updateTemuPreviewOnly()"></td></tr>
                <tr><td class="px-2 fw-semibold">开 户 银 行 (Bank)</td><td><input type="text" class="excel-cell-input" value="${temuState.bank.bankName}" placeholder="Nama Bank..." oninput="temuState.bank.bankName=this.value; updateTemuPreviewOnly()"></td></tr>
                <tr><td class="px-2 fw-semibold">帐 号 (Account No.)</td><td><input type="text" class="excel-cell-input font-monospace" value="${temuState.bank.accountNo}" placeholder="No. Rekening..." oninput="temuState.bank.accountNo=this.value; updateTemuPreviewOnly()"></td></tr>
                <tr style="background:#F0FDFA;"><td class="px-2 fw-bold text-dark">付 款 金 额 (Total Payment)</td><td class="text-end px-2 fw-bold" style="color:#0F766E; font-size:13px;" id="temuGrandPayCell">$0.00</td></tr>
            `;

            recalcTemuTotals();
        }

        function recalcTemuTotals() {
            const annAmt = temuState.annotator.kpiRatio * temuState.annotator.pricePerHour * temuState.annotator.effectiveHours;
            const tlAmt = temuState.tl.kpiRatio * temuState.tl.pricePerHour * temuState.tl.effectiveHours;
            let dedTotal = 0;
            temuState.deductions.forEach((d, i) => {
                const rt = d.qty * d.amountPerCase;
                dedTotal += rt;
                const el = document.getElementById(`temuDedRow_${i}`);
                if (el) el.textContent = '$' + fmtUsd(rt);
            });
            const grandTotal = annAmt + tlAmt - dedTotal;

            const annEl = document.getElementById('temuAnnAmtCell');
            const tlEl = document.getElementById('temuTlAmtCell');
            const dedFoot = document.getElementById('temuDeductionFoot');
            const sumBody = document.getElementById('temuSummaryBody');
            const payEl = document.getElementById('temuGrandPayCell');

            if (annEl) annEl.textContent = '$' + fmtUsd(annAmt);
            if (tlEl) tlEl.textContent = '$' + fmtUsd(tlAmt);
            if (dedFoot) dedFoot.innerHTML = `<tr><td colspan="3" class="text-end text-muted" style="font-size:11px;">Deduction amount</td><td class="text-end fw-bold text-danger">$${fmtUsd(dedTotal)}</td></tr>`;
            if (sumBody) {
                sumBody.innerHTML = `
                    <tr><td class="px-2 fw-semibold">Annotator amount</td><td class="text-end px-2 fw-bold text-dark">$${fmtUsd(annAmt)}</td></tr>
                    <tr><td class="px-2 fw-semibold">TL amount</td><td class="text-end px-2 fw-bold text-dark">$${fmtUsd(tlAmt)}</td></tr>
                    <tr><td class="px-2 fw-semibold">Deduction amount</td><td class="text-end px-2 fw-bold text-danger">$${fmtUsd(dedTotal)}</td></tr>
                `;
            }
            if (payEl) payEl.textContent = '$' + fmtUsd(grandTotal);
            updateTemuPreviewOnly();
        }

        function updateTemuPreviewOnly() {
            const title = document.getElementById('temuBillTitle')?.value || 'Settlement bill';
            const desc = document.getElementById('temuBusinessDesc')?.value || '';
            const badge = document.getElementById('temuPreviewTitleBadge');
            const box = document.getElementById('temuPreviewBox');
            if (badge) badge.textContent = title;
            if (!box) return;

            const annAmt = temuState.annotator.kpiRatio * temuState.annotator.pricePerHour * temuState.annotator.effectiveHours;
            const tlAmt = temuState.tl.kpiRatio * temuState.tl.pricePerHour * temuState.tl.effectiveHours;
            const dedTotal = temuState.deductions.reduce((s, d) => s + (d.qty * d.amountPerCase), 0);
            const grandTotal = annAmt + tlAmt - dedTotal;

            box.innerHTML = `
                <div class="mb-3">
                    <div class="fw-bold text-dark" style="font-size: 14px;">${title}</div>
                    <div class="text-muted" style="font-size: 12px;">${desc}</div>
                </div>
                <div class="lines-table-wrap mb-3">
                    <table class="lines-table border">
                        <thead>
                            <tr>
                                <th>Position</th>
                                <th>Month</th>
                                <th>Business Metrics</th>
                                <th class="th-num">Performance</th>
                                <th class="th-num">KPI</th>
                                <th class="th-num">All</th>
                            </tr>
                        </thead>
                        <tbody>
                            ${temuState.metrics.map(m => `
                                <tr>
                                    <td class="fw-semibold text-dark">${m.position || '—'}</td>
                                    <td>${m.month}</td>
                                    <td>${m.metric}</td>
                                    <td class="td-num">${m.performance}</td>
                                    <td class="td-num">${m.kpi}</td>
                                    <td class="td-num">${m.all !== '' ? m.all : '—'}</td>
                                </tr>
                            `).join('')}
                        </tbody>
                    </table>
                </div>
                <div class="row g-3">
                    <div class="col-md-6">
                        <table class="lines-table border">
                            <tbody>
                                <tr><td class="fw-semibold">Annotator amount</td><td class="td-actual">$${fmtUsd(annAmt)}</td></tr>
                                <tr><td class="fw-semibold">TL amount</td><td class="td-actual">$${fmtUsd(tlAmt)}</td></tr>
                                <tr><td class="fw-semibold">Deduction amount</td><td class="td-gap-neg">$${fmtUsd(dedTotal)}</td></tr>
                            </tbody>
                        </table>
                    </div>
                    <div class="col-md-6">
                        <table class="lines-table border">
                            <tbody>
                                <tr><td class="text-muted">收 款 单 位</td><td class="fw-semibold">${temuState.bank.beneficiary || '—'}</td></tr>
                                <tr><td class="text-muted">开 户 银 行</td><td>${temuState.bank.bankName || '—'}</td></tr>
                                <tr><td class="text-muted">帐 号</td><td class="font-monospace">${temuState.bank.accountNo || '—'}</td></tr>
                                <tr style="background:#F0FDFA;"><td class="fw-bold text-dark">付 款 金 额 (Total USD)</td><td class="td-actual fs-6">$${fmtUsd(grandTotal)}</td></tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            `;
        }

        /* =========================================================
           GOOGLE FINANCE EXCHANGE RATE (MODEL GOOGLE FINANCE.XLSX)
        ========================================================= */
        const GF_MONTHS = ['Jan 2026', 'Feb 2026', 'Mar 2026', 'Apr 2026', 'May 2026', 'Jun 2026', 'Jul 2026', 'Aug 2026', 'Sep 2026', 'Oct 2026', 'Nov 2026', 'Dec 2026'];
        let gfRows = [
            [16668, 16758.4, 16795, 16924.1, 17288.5, 17864, 17998, 18022, 17697.2, 17922.8, 18113.9, null],
            [16683, 16758.4, 16863, 16959, 17288.5, 17858, 17787.9, 18030, 17723, 17860.4, 17472.2, null],
            [16683, 16759, 16898.1, 16974.8, 17288.5, 18004.2, 17987.3, 17963.3, 17618.1, 17860.4, 17536.1, null],
            [16683, 16800, 16865, 16974.8, 17346.2, 17955.5, 17987.3, 17963, 17623.5, 17909, 17509.2, null],
            [16727.2, 16879.9, 16913.1, 16988, 17389.8, 18088.9, 17998, 17873, 17623.5, 17887.9, 17479.2, null],
            [16742, 16843.5, 16923.7, 17015.3, 17296.9, 18088.9, 18046, 17912, 17638, 17829, 18095.4, null],
            [16753, 16843.5, 16923.7, 17027.4, 17294.9, 18029, 17979, 17794, 17664, 17877.5, 18095.4, null],
            [16805.7, 16843.5, 16923.7, 17005.5, 17339.3, 18190.3, 18125, 17794, 17588, 17807.5, 18095.4, null],
            [16826.7, 16796, 16886, 17059, 17339.3, 18031, 18125, 17794, 17501, 17863.6, 18058.3, null],
            [16826.7, 16778, 16852, 17076.3, 17358, 17875.9, 18074, 17791, 17588.1, 17863.6, 17378.1, null],
            [16826.7, 16793.9, 16884, 17076.3, 17413, 17921, 18074, 17822, 17600, 17910, 17489.5, null],
            [16859.4, 16809, 16908, 17083, 17549, 17759.3, 18065, 17853, 17600, 17913, 17633.1, null],
            [16840.8, 16826.1, 16952.1, 17079.2, 17500, 17759.3, 18111, 17863, 17630, 17866.5, 18222.4, null],
            [16845.1, 16826.1, 16952.1, 17129, 17530.6, 17772, 18157, 17821.1, 17636, 17823.7, 18222.4, null],
            [16878.9, 16826.1, 16952.1, 17146.1, 17587, 17716, 18068.8, 17821.1, 17665, 18020.1, 18222.4, null],
            [16876.6, 16806.6, 16953.1, 17123, 17587, 17730, 17985, 17830, 17718, 18046, 17595.4, null],
            [16876.6, 16840, 16971.3, 17101.9, 17586, 17891, 17937.9, 17824, 17757, 18046, 17660, null],
            [16876.6, 16915.3, 17041.7, 17133, 17701, 17794.4, 17937.9, 17768.5, 17805.1, 18056, 17637.2, null],
            [16939, 16887.2, 16915.9, 17133, 17777, 17820.9, 17934, 17807, 17805.1, 18041, 18254, null],
            [16960.1, 16843.4, 16959.3, 17123.8, 17658.4, 17820.9, 17931, 17755, 17806, 17985.4, 18286, null],
            [16897, 16843.4, 16959.3, 17133.1, 17692, 17788, 17911, 17644.5, 17846, 18008, 18286, null],
            [16820, 16843.4, 16959.3, 17199.5, 17678.7, 17862, 17917, 17644.5, 17805, 18053, 18286, null],
            [16770, 16804.3, 16865.1, 17329, 17678.7, 17916, 17967, 17655, 17837.3, 18081, 18182, null],
            [16770, 16816.8, 16797.3, 17200.8, 17692, 17990, 17915, 17714.6, 17559.5, 18081, 18214, null],
            [16770, 16749.8, 16749.6, 17200.8, 17762, 17995, 17915, 17695, 17886.4, 18081, 18242.8, null],
            [16734, 16749, 16925, 17246, 17699.7, 17832.1, 17958, 17778, 17886.4, 18144, 17708, null],
            [16674.7, 16795, 16971.5, 17216, 17804, 17832.1, 18053, 17749, 17950, 18139.5, 18349.9, null],
            [16722.8, 16795, 16971.5, 17244, 17840, 17830, 18053, 17749, 17980.3, 18065.4, 18349.9, null],
            [16778.3, null, 16958, 17334.2, 17816, 17925, 18079, 17749, 17736.4, 18070.4, 18349.9, null],
            [16758.4, null, 16975.4, 17311, 17816, 17935, 18040.1, 17749, 17884.8, 18107.5, 18249, null],
            [16758.4, null, 16949.3, null, 17817, null, 18022, 17689.9, null, 18127.15, null, null]
        ];

        function getGfMonthAvg(mIdx) {
            let sum = 0, cnt = 0;
            gfRows.forEach(row => {
                const v = row[mIdx];
                if (v !== null && v !== '' && !isNaN(Number(v))) {
                    sum += Number(v);
                    cnt++;
                }
            });
            return cnt > 0 ? (sum / cnt) : null;
        }

        function renderGoogleFinance() {
            const gHead = document.getElementById('gfGridHead');
            const gBody = document.getElementById('gfGridBody');
            const pHead = document.getElementById('gfPreviewHead');
            const pBody = document.getElementById('gfPreviewBody');
            if (!gHead || !gBody) return;

            gHead.innerHTML = `
                <tr>
                    <th style="background:#EFF6FF;">Bulan</th>
                    ${GF_MONTHS.map(m => `<th style="background:#EFF6FF; color:#0369A1;">${m}</th>`).join('')}
                </tr>
                <tr style="background:#F0FDFA;">
                    <th style="color:#0F766E;">AVERAGE</th>
                    ${GF_MONTHS.map((_, mi) => {
                        const avg = getGfMonthAvg(mi);
                        return `<th id="gfAvg_${mi}" style="text-align:right; color:#0F766E; background:#F0FDFA;">${avg !== null ? avg.toLocaleString('id-ID', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) : '—'}</th>`;
                    }).join('')}
                </tr>
                <tr>
                    <th>Date</th>
                    ${GF_MONTHS.map(() => `<th>Rate 1 USD to IDR</th>`).join('')}
                </tr>
            `;

            gBody.innerHTML = gfRows.map((row, rIdx) => `
                <tr>
                    <td class="excel-rownum">${rIdx + 1}</td>
                    ${row.map((val, mIdx) => `
                        <td>
                            <input type="number" step="any" class="excel-cell-input num" style="min-width: 96px;"
                                value="${val !== null ? val : ''}" placeholder="—"
                                oninput="gfRows[${rIdx}][${mIdx}] = this.value === '' ? null : Number(this.value); recalcGfAverages();"
                                onpaste="handleGfPaste(event, ${rIdx}, ${mIdx})">
                        </td>
                    `).join('')}
                </tr>
            `).join('');

            if (pHead && pBody) {
                pHead.innerHTML = `<tr><th>Bulan</th>${GF_MONTHS.map(m => `<th class="th-num">${m}</th>`).join('')}</tr>`;
                recalcGfAverages();
            }
        }

        function recalcGfAverages() {
            const pBody = document.getElementById('gfPreviewBody');
            const avgs = GF_MONTHS.map((_, mi) => {
                const avg = getGfMonthAvg(mi);
                const el = document.getElementById(`gfAvg_${mi}`);
                if (el) el.textContent = avg !== null ? avg.toLocaleString('id-ID', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) : '—';
                return avg;
            });
            if (pBody) {
                pBody.innerHTML = `
                    <tr>
                        <td class="fw-bold text-dark">AVERAGE (1 USD &rarr; IDR)</td>
                        ${avgs.map(a => `<td class="td-actual">${a !== null ? a.toLocaleString('id-ID', { minimumFractionDigits: 2, maximumFractionDigits: 2 }) : '—'}</td>`).join('')}
                    </tr>
                `;
            }
        }

        function handleGfPaste(e, startRow, startCol) {
            const text = (e.clipboardData || window.clipboardData).getData('text');
            if (!text || (!text.includes('\t') && !text.includes('\n'))) return;
            e.preventDefault();
            const lines = text.replace(/\r/g, '').split('\n').filter(l => l.trim() !== '');
            lines.forEach((line, rOff) => {
                const tr = startRow + rOff;
                if (tr >= gfRows.length) return;
                line.split('\t').forEach((val, cOff) => {
                    const tc = startCol + cOff;
                    if (tc < 12) {
                        const num = Number(val.trim().replace(/[^0-9.-]/g, ''));
                        gfRows[tr][tc] = val.trim() === '' || isNaN(num) ? null : num;
                    }
                });
            });
            renderGoogleFinance();
            showToast('Data Google Finance berhasil di-paste dari Excel');
        }

        function importGfExcel(input) {
            if (!input.files || !input.files[0]) return;
            const file = input.files[0];
            if (typeof XLSX === 'undefined') return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
                const ws = wb.Sheets[wb.SheetNames[0]];
                const rawRows = XLSX.utils.sheet_to_json(ws, { header: 1, raw: true, defval: null });
                // Cari baris yang dimulai dengan Date = 1 (row index 3 di Model Google Finance.xlsx)
                let startIdx = rawRows.findIndex(r => r && String(r[0]).trim() === '1');
                if (startIdx < 0) startIdx = 0;
                for (let d = 0; d < 31; d++) {
                    const src = rawRows[startIdx + d];
                    if (!src) continue;
                    for (let m = 0; m < 12; m++) {
                        const v = src[m + 1];
                        gfRows[d][m] = (v !== null && v !== undefined && v !== '' && !isNaN(Number(v))) ? Number(v) : null;
                    }
                }
                renderGoogleFinance();
                showToast(`File "${file.name}" berhasil di-import ke Google Finance Exchange Rate`);
                input.value = '';
            };
            reader.readAsArrayBuffer(file);
        }

        /* =========================================================
           OVERTIME (FORMAT DINAMIS PER PROJECT + SUM NOMINAL -> REVENUE)
        ========================================================= */
        let overtimeMode = 'manual';
        let overtimeUploadedFile = null;
        let overtimeHeaders = [];
        let overtimeRows = [];
        let overtimeUniqueRows = [];

        const overtimeLogicMaster = {
            '031102': { nominalCol: '', filterCol: '', filterVal: '', skipTotalRow: true, validation: '', backendSyncedAt: '' },
            '039301': { nominalCol: '', filterCol: '', filterVal: '', skipTotalRow: true, validation: '', backendSyncedAt: '' },
            '033106': { nominalCol: '', filterCol: '', filterVal: '', skipTotalRow: true, validation: '', backendSyncedAt: '' },
            '022988': { nominalCol: '', filterCol: '', filterVal: '', skipTotalRow: true, validation: '', backendSyncedAt: '' }
        };

        function getActiveOvertimeRule() {
            return { nominalCol: 'Total Overtime', filterCol: '', filterVal: '', skipTotalRow: true };
        }

        function parseOvertimeNumber(val) {
            if (typeof val === 'number') return isNaN(val) ? 0 : val;
            let s = String(val ?? '').trim();
            if (!s) return 0;
            const neg = /^-/.test(s) || /\(.*\)/.test(s);
            s = s.replace(/rp\.?/ig, '').replace(/[()]/g, '').trim();
            if (/^\d{1,3}(,\d{3})+(\.\d+)?$/.test(s)) {
                s = s.replace(/,/g, '');
            } else if (/^\d{1,3}(\.\d{3})+(,\d+)?$/.test(s)) {
                s = s.replace(/\./g, '').replace(',', '.');
            } else if (/^\d+,\d{1,2}$/.test(s)) {
                s = s.replace(',', '.');
            } else {
                s = s.replace(/[^0-9.-]/g, '');
            }
            const n = Number(s) || 0;
            return neg ? -Math.abs(n) : n;
        }

        function resolveOvertimeColIndex(headers, preferredName, fallbackRegex) {
            const norm = headers.map(h => String(h || '').trim().toLowerCase());
            if (preferredName) {
                const pref = preferredName.trim().toLowerCase();
                let idx = norm.indexOf(pref);
                if (idx >= 0) return idx;
                idx = norm.findIndex(h => h.includes(pref) || pref.includes(h));
                if (idx >= 0) return idx;
            }
            if (fallbackRegex) {
                const idx = norm.findIndex(h => fallbackRegex.test(h));
                if (idx >= 0) return idx;
            }
            return -1;
        }

        function computeOvertimeSummary() {
            const rule = getActiveOvertimeRule();
            let nomIdx = -1;
            if (rule.nominalCol) {
                nomIdx = resolveOvertimeColIndex(overtimeHeaders, rule.nominalCol, null);
            }
            if (nomIdx < 0) {
                nomIdx = resolveOvertimeColIndex(overtimeHeaders, 'Total Overtime', /^total\s*overtime$/i);
            }
            if (nomIdx < 0) {
                nomIdx = resolveOvertimeColIndex(overtimeHeaders, '', /^(nominal|amount|total\s*biaya|grand\s*total|ot\s*fee)$/i);
            }
            if (nomIdx < 0) {
                nomIdx = resolveOvertimeColIndex(overtimeHeaders, '', /\b(total\s*overtime|nominal|grand\s*total|ot\s*fee|biaya|harga)\b/i);
            }
            const hrsIdx = resolveOvertimeColIndex(overtimeHeaders, 'Total Jam Lembur', /\b(total\s*jam\s*lembur|hours|jam|total\s*\(hours\)|durasi)\b/i);
            const filterIdx = rule.filterCol ? resolveOvertimeColIndex(overtimeHeaders, rule.filterCol, null) : -1;
            const targetFilter = String(rule.filterVal || '').trim().toLowerCase();

            let totalNominal = 0;
            let totalHours = 0;
            let matchedCount = 0;

            overtimeRows.forEach(row => {
                if (!Array.isArray(row)) return;
                if (rule.skipTotalRow !== false) {
                    const isTotalRow = row.some((c, ci) => ci !== nomIdx && /^(grand\s*)?(sub)?total(\s+(overtime|keseluruhan|all|amount|biaya|nominal))?$/i.test(String(c || '').trim()));
                    if (isTotalRow) return;
                }
                if (filterIdx >= 0 && targetFilter) {
                    const cellVal = String(row[filterIdx] ?? '').trim().toLowerCase();
                    if (cellVal !== targetFilter) return;
                }
                matchedCount++;
                if (nomIdx >= 0) totalNominal += parseOvertimeNumber(row[nomIdx]);
                if (hrsIdx >= 0 && hrsIdx !== nomIdx) totalHours += parseOvertimeNumber(row[hrsIdx]);
            });

            return { totalNominal, totalHours, matchedCount, nomIdx, hrsIdx, filterIdx, rule };
        }

        function updateOtLogicField(pCode, field, val) {
            const entry = overtimeLogicMaster[pCode];
            if (!entry) return;
            entry[field] = val;
            const prevEl = document.getElementById(`otRulePreview_${pCode}`);
            if (prevEl) {
                const fDesc = (entry.filterCol && entry.filterVal) ? `WHERE ${entry.filterCol} = "${entry.filterVal}"` : 'Semua Baris';
                prevEl.textContent = entry.nominalCol
                    ? `Logic: SUM([${entry.nominalCol}]) ${fDesc} → Reflect Revenue`
                    : 'Logic: (Isi Kolom Nominal Acuan terlebih dahulu)';
            }
        }

        function validateOtLogic(pCode, decision) {
            const entry = overtimeLogicMaster[pCode];
            if (!entry) return;
            const nomEl = document.getElementById(`otNomColInput_${pCode}`);
            const fColEl = document.getElementById(`otFilterColInput_${pCode}`);
            const fValEl = document.getElementById(`otFilterValInput_${pCode}`);
            const skipEl = document.getElementById(`otSkipTotalChk_${pCode}`);
            if (nomEl) entry.nominalCol = nomEl.value;
            if (fColEl) entry.filterCol = fColEl.value;
            if (fValEl) entry.filterVal = fValEl.value;
            if (skipEl) entry.skipTotalRow = skipEl.checked;
            if (decision === 'YES' && !String(entry.nominalCol || '').trim()) {
                showToast('Isi nama Kolom Nominal acuan terlebih dahulu sebelum klik YES');
                return;
            }
            entry.validation = decision;
            if (decision === 'YES') {
                const nowStr = new Date().toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
                entry.backendSyncedAt = `Synced @ ${nowStr}`;
                const activeProject = PROJECTS[state.projectIndex];
                if (activeProject && activeProject.code === pCode) {
                    renderOvertimeTable();
                    if (typeof renderRevenueTable === 'function') renderRevenueTable();
                }
                showToast(`Validasi YES: Logic Overtime [${pCode}] (SUM "${entry.nominalCol}") aktif & di-reflect ke Revenue!`);
            } else {
                entry.backendSyncedAt = 'Hold (Rejected)';
                showToast(`Validasi NO: Logic Overtime [${pCode}] ditahan.`);
            }
            renderOtLogicMasterTable();
        }

        function cancelOtBackendLogic(pCode) {
            const entry = overtimeLogicMaster[pCode];
            if (!entry) return;
            entry.validation = '';
            entry.backendSyncedAt = 'Dibatalkan dari Backend';
            const activeProject = PROJECTS[state.projectIndex];
            if (activeProject && activeProject.code === pCode) {
                renderOvertimeTable();
                if (typeof renderRevenueTable === 'function') renderRevenueTable();
            }
            renderOtLogicMasterTable();
            showToast(`Logic Overtime [${pCode}] dibatalkan dari Backend.`);
        }

        function clearOtLogicRowData(pCode) {
            const prev = overtimeLogicMaster[pCode] || {};
            const isRunning = prev.validation === 'YES';
            overtimeLogicMaster[pCode] = {
                nominalCol: '',
                filterCol: '',
                filterVal: '',
                skipTotalRow: true,
                validation: isRunning ? 'YES' : '',
                backendSyncedAt: isRunning ? (prev.backendSyncedAt || 'Active') : ''
            };
            renderOtLogicMasterTable();
            showToast(isRunning
                ? `Draft Library Overtime [${pCode}] dihapus. Status Backend tetap berjalan hingga klik "Batalkan Backend".`
                : `Data logic Overtime [${pCode}] berhasil dihapus/reset.`);
        }

        function renderOtLogicMasterTable() {
            const tbody = document.getElementById('otLogicMasterBody');
            if (!tbody) return;
            let activeCount = 0;
            tbody.innerHTML = PROJECTS.map(p => {
                const entry = overtimeLogicMaster[p.code] || (overtimeLogicMaster[p.code] = { nominalCol: '', filterCol: '', filterVal: '', skipTotalRow: true, validation: '', backendSyncedAt: '' });
                if (entry.validation === 'YES') activeCount++;
                const isYes = entry.validation === 'YES';
                const isNo = entry.validation === 'NO';
                const filterDesc = (entry.filterCol && entry.filterVal) ? `WHERE ${entry.filterCol} = "${entry.filterVal}"` : 'Semua Baris';
                const processHtml = isYes
                    ? `<div class="status-badge status-approved mb-1"><i class="bi bi-check-circle-fill me-1"></i>RUN TO BACKEND</div><div style="font-size:10.5px; color:#0F766E; font-weight:600;">${entry.backendSyncedAt || 'Active'}</div><button type="button" class="btn btn-sm btn-outline-danger mt-2" style="font-size:10.5px; padding:2px 8px;" onclick="cancelOtBackendLogic('${p.code}')"><i class="bi bi-stop-circle me-1"></i>Batalkan Backend</button>`
                    : (isNo
                        ? `<div class="status-badge" style="background:#FEE2E2; color:#B91C1C;"><i class="bi bi-x-circle-fill me-1"></i>HOLD / REVISI</div>`
                        : (entry.backendSyncedAt === 'Dibatalkan dari Backend'
                            ? `<div class="status-badge" style="background:#FEF3C7; color:#92400E;"><i class="bi bi-slash-circle me-1"></i>Dibatalkan dari Backend</div>`
                            : `<div class="status-badge status-draft">Menunggu Validasi</div>`));

                return `
                    <tr>
                        <td style="vertical-align: top; padding: 10px 12px;">
                            <div class="fw-bold text-dark" style="font-size:12.5px;">[${p.code}]</div>
                            <div class="text-muted" style="font-size:11.5px;">${p.name}</div>
                        </td>
                        <td style="vertical-align: top; padding: 10px;">
                            <div class="row g-2 mb-2">
                                <div class="col-md-4">
                                    <label class="bak-micro-label mb-1">KOLOM NOMINAL ACUAN</label>
                                    <input type="text" id="otNomColInput_${p.code}" class="bak-field-input" style="height:30px; font-size:11.5px;" value="${String(entry.nominalCol || '').replace(/"/g, '&quot;')}" placeholder="Nominal / Amount / Total" oninput="updateOtLogicField('${p.code}', 'nominalCol', this.value)" onchange="updateOtLogicField('${p.code}', 'nominalCol', this.value)">
                                </div>
                                <div class="col-md-4">
                                    <label class="bak-micro-label mb-1">FILTER KOLOM (OPSIONAL)</label>
                                    <input type="text" id="otFilterColInput_${p.code}" class="bak-field-input" style="height:30px; font-size:11.5px;" value="${String(entry.filterCol || '').replace(/"/g, '&quot;')}" placeholder="Contoh: Status OT" oninput="updateOtLogicField('${p.code}', 'filterCol', this.value)" onchange="updateOtLogicField('${p.code}', 'filterCol', this.value)">
                                </div>
                                <div class="col-md-4">
                                    <label class="bak-micro-label mb-1">NILAI FILTER (OPSIONAL)</label>
                                    <input type="text" id="otFilterValInput_${p.code}" class="bak-field-input" style="height:30px; font-size:11.5px;" value="${String(entry.filterVal || '').replace(/"/g, '&quot;')}" placeholder="Contoh: Implemented" oninput="updateOtLogicField('${p.code}', 'filterVal', this.value)" onchange="updateOtLogicField('${p.code}', 'filterVal', this.value)">
                                </div>
                            </div>
                            <div class="d-flex justify-content-between align-items-center flex-wrap gap-2">
                                <label class="d-flex align-items-center gap-1 mb-0" style="font-size:11px; cursor:pointer;">
                                    <input type="checkbox" id="otSkipTotalChk_${p.code}" ${entry.skipTotalRow !== false ? 'checked' : ''} onchange="updateOtLogicField('${p.code}', 'skipTotalRow', this.checked)">
                                    <span>Auto-skip baris TOTAL / GRAND TOTAL</span>
                                </label>
                                <span id="otRulePreview_${p.code}" class="badge bg-light text-dark border" style="font-size:10.5px; font-weight:600;">
                                    ${entry.nominalCol ? `Logic: SUM([${entry.nominalCol}]) ${filterDesc} &rarr; Reflect Revenue` : 'Logic: (Isi Kolom Nominal Acuan terlebih dahulu)'}
                                </span>
                            </div>
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center;">
                            <div class="d-flex gap-1 justify-content-center">
                                <button type="button" class="btn btn-sm ${isYes ? 'btn-success' : 'btn-outline-success'}" style="font-size:11px; font-weight:700; min-width:56px;" onclick="validateOtLogic('${p.code}', 'YES')">YES</button>
                                <button type="button" class="btn btn-sm ${isNo ? 'btn-danger' : 'btn-outline-danger'}" style="font-size:11px; font-weight:700; min-width:56px;" onclick="validateOtLogic('${p.code}', 'NO')">NO</button>
                            </div>
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center; background: ${isYes ? '#F0FDF4' : '#FFFBEB'};">
                            ${processHtml}
                        </td>
                        <td style="vertical-align: top; padding: 10px; text-align: center;">
                            <button type="button" class="btn btn-sm btn-outline-danger" style="font-size:11px; white-space:nowrap;" onclick="clearOtLogicRowData('${p.code}')">
                                <i class="bi bi-trash me-1"></i>Hapus Data
                            </button>
                        </td>
                    </tr>
                `;
            }).join('');

            const bEl = document.getElementById('otLogicActiveBadge');
            if (bEl) bEl.textContent = `${activeCount} aktif di Backend`;
        }

        function setOvertimeMode(mode) {
            overtimeMode = mode;
            const isManual = mode === 'manual';
            document.getElementById('otBtnManual').classList.toggle('active', isManual);
            document.getElementById('otBtnAttach').classList.toggle('active', !isManual);
            document.getElementById('otModeBadge').textContent = isManual ? 'Input Manual' : 'Attach File';
            document.getElementById('otManualBox').style.display = isManual ? 'block' : 'none';
            document.getElementById('otAttachBox').style.display = isManual ? 'none' : 'block';
            document.getElementById('otBtnImportExcel').style.display = isManual ? 'inline-flex' : 'none';
            document.getElementById('otBtnAddRow').style.display = isManual ? 'inline-flex' : 'none';
            document.getElementById('otBtnClearFile').style.display = (!isManual && overtimeUploadedFile) ? 'inline-flex' : 'none';

            if (isManual) {
                renderOvertimeTable();
            } else {
                renderOvertimePreview();
            }
        }

        function hasActiveOvertimeLibraryRule() {
            return true;
        }

        function ensureOvertimeLibraryRule() {
            if (hasActiveOvertimeLibraryRule()) return true;
            const activeProject = PROJECTS[state.projectIndex];
            const lbl = document.getElementById('otReqModalProjectName');
            if (lbl && activeProject) lbl.textContent = `[${activeProject.code}] ${activeProject.name}`;
            const modalEl = document.getElementById('otLibraryRequiredModal');
            if (modalEl && typeof bootstrap !== 'undefined') {
                bootstrap.Modal.getOrCreateInstance(modalEl).show();
            } else {
                alert('Aturan Overtime di Library / Backend belum diisi & divalidasi YES. Silakan isi di Library BAK -> Logic Additional Support File Master -> Overtime terlebih dahulu.');
            }
            return false;
        }

        function goToOvertimeLibraryMaster() {
            const modalEl = document.getElementById('otLibraryRequiredModal');
            if (modalEl && typeof bootstrap !== 'undefined') {
                const inst = bootstrap.Modal.getInstance(modalEl);
                if (inst) inst.hide();
            }
            if (typeof switchMainTab === 'function') switchMainTab('library');
            if (typeof switchLibSubMenu === 'function') switchLibSubMenu('logic');
            if (typeof switchLogicFileTab === 'function') switchLogicFileTab('overtime');
        }

        // Data ter-freeze dari Backend ("Model Sumber Overtime.xlsx": 13 karyawan, 175 baris lembur periode 16 Sep - 15 Oct 2026)
        const FROZEN_MODEL_SUMBER_OT = [
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '19-Sep-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '23-Sep-2026', shift: 'P15', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '24-Sep-2026', shift: 'P15', splHours: 0.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '26-Sep-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P15', splHours: 1, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '03-Oct-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '05-Oct-2026', shift: 'P1', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '07-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '09-Oct-2026', shift: 'P15A', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '10-Oct-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '22-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P2', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '05-Oct-2026', shift: 'P1', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '09-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '22-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '25-Sep-2026', shift: 'P15A', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '07-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2251012', name: 'Ananda Prastyani', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P15', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 1, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '23-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 4, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '05-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '06-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 4.5, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '09-Oct-2026', shift: 'P15A', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P15', splHours: 1, fixIncome: 5730000 },
            { nik: '2250659', name: 'Arya Candra Mahendra', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P15', splHours: 1, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 3, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '22-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '23-Sep-2026', shift: 'P15', splHours: 0.5, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '24-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '29-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 4.5, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '06-Oct-2026', shift: 'P1', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '07-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '09-Oct-2026', shift: 'P15A', splHours: 2, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P15', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250658', name: 'Febby Yoga Pratama', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 1, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '23-Sep-2026', shift: 'P15', splHours: 0.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '24-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '25-Sep-2026', shift: 'P15A', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 0.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '05-Oct-2026', shift: 'P1', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '06-Oct-2026', shift: 'P1', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 1, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P15', splHours: 1, fixIncome: 5730000 },
            { nik: '2251011', name: 'FX Dimas Aji Bramantyo', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '22-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P2', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '05-Oct-2026', shift: 'P1', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261659', name: 'Jeffri Wardana', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '19-Sep-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '23-Sep-2026', shift: 'P15', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '24-Sep-2026', shift: 'P15', splHours: 0.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '26-Sep-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P15', splHours: 1, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '03-Oct-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '05-Oct-2026', shift: 'P1', splHours: 3, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '07-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '09-Oct-2026', shift: 'P15A', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '10-Oct-2026', shift: 'Day Off', splHours: 8, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P15', splHours: 2, fixIncome: 5730000 },
            { nik: '2261287', name: 'Julian Aldi Pramono', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261658', name: 'Mochamad Chamim Imron', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261658', name: 'Mochamad Chamim Imron', title: 'Staff HR HO', date: '29-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261658', name: 'Mochamad Chamim Imron', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261658', name: 'Mochamad Chamim Imron', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2261658', name: 'Mochamad Chamim Imron', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 1, fixIncome: 5730000 },
            { nik: '2261658', name: 'Mochamad Chamim Imron', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261806', name: 'Probo Novian Candra', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261806', name: 'Probo Novian Candra', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261806', name: 'Probo Novian Candra', title: 'Staff HR HO', date: '29-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2261806', name: 'Probo Novian Candra', title: 'Staff HR HO', date: '30-Sep-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2261806', name: 'Probo Novian Candra', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '09-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2262284', name: 'Reza Galieno Karimulloh', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 3, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '22-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '25-Sep-2026', shift: 'P15A', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '07-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250656', name: 'Ria Andani', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 3, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '07-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '13-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2250657', name: 'Tiya Asmahwati', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '16-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '17-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '12-Oct-2026', shift: 'P2', splHours: 1, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2251545', name: 'Vinny Ismala', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P2', splHours: 1.5, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '18-Sep-2026', shift: 'P15A', splHours: 3, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '21-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '22-Sep-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '28-Sep-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '01-Oct-2026', shift: 'P1', splHours: 0.5, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '02-Oct-2026', shift: 'P1', splHours: 2, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '08-Oct-2026', shift: 'P15', splHours: 3.5, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '14-Oct-2026', shift: 'P15', splHours: 3, fixIncome: 5730000 },
            { nik: '2251010', name: 'Wildan Iqbal', title: 'Staff HR HO', date: '15-Oct-2026', shift: 'P15', splHours: 2.5, fixIncome: 5730000 }
        ];

        function formatOtHoursHHMM(decHours) {
            const totalMin = Math.round((Number(decHours) || 0) * 60);
            const h = String(Math.floor(totalMin / 60)).padStart(2, '0');
            const m = String(totalMin % 60).padStart(2, '0');
            return `${h}:${m}`;
        }

        function buildOvertimeDetailRowsFromUnique(otItems) {
            const fixByNik = {};
            overtimeUniqueRows.forEach(u => {
                fixByNik[`${u.nik}|${u.name}`] = Number(u.fixIncome) || 0;
            });
            return otItems.map(r => {
                const key = `${r.nik}|${r.name}`;
                const fix = Object.prototype.hasOwnProperty.call(fixByNik, key) ? fixByNik[key] : (Number(r.fixIncome) || 0);
                const isDayOff = r.shift.toLowerCase() === 'day off';
                const h1 = isDayOff ? 0 : Math.min(1, r.splHours);
                const h2 = isDayOff ? r.splHours : Math.max(0, r.splHours - h1);
                const amt1 = Math.round((h1 * 1.5 * (fix / 173)) * 100) / 100;
                const amt2 = Math.round((h2 * 2 * (fix / 173)) * 100) / 100;
                const totalOt = Math.round((amt1 + amt2) * 100) / 100;
                return [
                    r.nik,
                    r.name,
                    r.title,
                    r.date,
                    fmtIdr(fix),
                    r.shift,
                    formatOtHoursHHMM(r.splHours),
                    h1 > 0 ? formatOtHoursHHMM(h1) : '',
                    amt1.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 }),
                    formatOtHoursHHMM(h2),
                    amt2.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 }),
                    totalOt.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 }),
                    ''
                ];
            });
        }

        function updateUniqueFixIncome(idx, val) {
            if (!overtimeUniqueRows[idx]) return;
            const newFix = Number(val) || 0;
            const target = overtimeUniqueRows[idx];
            target.fixIncome = newFix;

            // Reflect Fix Income baru ke seluruh baris Preview Data Overtime milik karyawan tsb
            const otItems = FROZEN_MODEL_SUMBER_OT.filter(r => (Number(r.splHours) || 0) > 0);
            if (overtimeRows.length === otItems.length && overtimeHeaders.includes('Total Overtime')) {
                overtimeRows = buildOvertimeDetailRowsFromUnique(otItems);
            } else {
                const nikIdx = resolveOvertimeColIndex(overtimeHeaders, 'NIK', /^nik$/i);
                const nameIdx = resolveOvertimeColIndex(overtimeHeaders, 'Name', /^(name|nama)$/i);
                const fixIdx = resolveOvertimeColIndex(overtimeHeaders, 'Fix Income', /fix\s*income/i);
                const shiftIdx = resolveOvertimeColIndex(overtimeHeaders, 'Code Shift', /shift/i);
                const hrsIdx = resolveOvertimeColIndex(overtimeHeaders, 'Total Jam Lembur', /total\s*jam|hours/i);
                const a1Idx = resolveOvertimeColIndex(overtimeHeaders, '1st Hour Amount', /1st\s*hour\s*amount/i);
                const a2Idx = resolveOvertimeColIndex(overtimeHeaders, '2nd Hour Amount', /2nd\s*hour\s*amount/i);
                const totIdx = resolveOvertimeColIndex(overtimeHeaders, 'Total Overtime', /^total\s*overtime$/i);

                overtimeRows.forEach(row => {
                    const matchNik = nikIdx >= 0 ? String(row[nikIdx] || '').trim() === target.nik : true;
                    const matchName = nameIdx >= 0 ? String(row[nameIdx] || '').trim() === target.name : true;
                    if (!matchNik || !matchName) return;
                    if (fixIdx >= 0) row[fixIdx] = fmtIdr(newFix);
                    if (hrsIdx >= 0 && totIdx >= 0) {
                        const hhmm = String(row[hrsIdx] || '0:0').split(':');
                        const decH = hhmm.length === 2 ? ((Number(hhmm[0]) || 0) + (Number(hhmm[1]) || 0) / 60) : parseOvertimeNumber(row[hrsIdx]);
                        const isDayOff = shiftIdx >= 0 && String(row[shiftIdx] || '').toLowerCase() === 'day off';
                        const h1 = isDayOff ? 0 : Math.min(1, decH);
                        const h2 = isDayOff ? decH : Math.max(0, decH - h1);
                        const amt1 = Math.round((h1 * 1.5 * (newFix / 173)) * 100) / 100;
                        const amt2 = Math.round((h2 * 2 * (newFix / 173)) * 100) / 100;
                        const totalOt = Math.round((amt1 + amt2) * 100) / 100;
                        if (a1Idx >= 0) row[a1Idx] = amt1.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
                        if (a2Idx >= 0) row[a2Idx] = amt2.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
                        row[totIdx] = totalOt.toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
                    }
                });
            }

            const totFix = overtimeUniqueRows.reduce((s, u) => s + (Number(u.fixIncome) || 0), 0);
            const uTotEl = document.getElementById('otUniqueTotalFixCell');
            if (uTotEl) uTotEl.textContent = 'Rp ' + fmtIdr(totFix);

            renderOvertimePreview();
            if (typeof renderRevenueTable === 'function') renderRevenueTable();
        }

        function extractUniqueOverviewFromTable() {
            const nikIdx = resolveOvertimeColIndex(overtimeHeaders, 'NIK', /^nik$/i);
            const nameIdx = resolveOvertimeColIndex(overtimeHeaders, 'Name', /^(name|nama|fullname)$/i);
            const titleIdx = resolveOvertimeColIndex(overtimeHeaders, 'Title', /^(title|position)$/i);
            const dateIdx = resolveOvertimeColIndex(overtimeHeaders, 'Date', /^date/i);
            const fixIdx = resolveOvertimeColIndex(overtimeHeaders, 'Fix Income', /fix\s*income/i);
            if (nikIdx < 0 && nameIdx < 0) {
                overtimeUniqueRows = [];
                return;
            }
            const seen = new Map();
            overtimeRows.forEach(row => {
                const nik = nikIdx >= 0 ? String(row[nikIdx] || '').trim() : '';
                const name = nameIdx >= 0 ? String(row[nameIdx] || '').trim() : '';
                if (!nik && !name) return;
                if (/^(grand\s*)?(sub)?total\b/i.test(name) || /^(grand\s*)?(sub)?total\b/i.test(nik)) return;
                const key = `${nik}|${name}`;
                const dVal = dateIdx >= 0 ? String(row[dateIdx] || '').trim() : '';
                if (!seen.has(key)) {
                    seen.set(key, {
                        nik: nik || '—',
                        name: name || '—',
                        title: titleIdx >= 0 ? (String(row[titleIdx] || '').trim() || '—') : '—',
                        firstDate: dVal,
                        lastDate: dVal,
                        fixIncome: fixIdx >= 0 ? parseOvertimeNumber(row[fixIdx]) : 0
                    });
                } else {
                    const prev = seen.get(key);
                    if (dVal) prev.lastDate = dVal;
                }
            });
            overtimeUniqueRows = Array.from(seen.values()).map(u => ({
                nik: u.nik,
                name: u.name,
                title: u.title,
                date: (u.firstDate && u.lastDate && u.firstDate !== u.lastDate) ? `${u.firstDate} – ${u.lastDate}` : (u.firstDate || '—'),
                fixIncome: u.fixIncome
            }));
        }

        function syncOvertimeFromBackendModel() {
            const otItems = FROZEN_MODEL_SUMBER_OT.filter(r => (Number(r.splHours) || 0) > 0);
            const seen = new Map();
            otItems.forEach(r => {
                const key = `${r.nik}|${r.name}`;
                if (!seen.has(key)) {
                    const existing = overtimeUniqueRows.find(u => `${u.nik}|${u.name}` === key);
                    seen.set(key, {
                        nik: r.nik,
                        name: r.name,
                        title: r.title,
                        firstDate: r.date,
                        lastDate: r.date,
                        fixIncome: existing ? existing.fixIncome : (Number(r.fixIncome) || 0)
                    });
                } else {
                    seen.get(key).lastDate = r.date;
                }
            });
            overtimeUniqueRows = Array.from(seen.values()).map(u => ({
                nik: u.nik,
                name: u.name,
                title: u.title,
                date: (u.firstDate && u.lastDate && u.firstDate !== u.lastDate) ? `${u.firstDate} – ${u.lastDate}` : u.firstDate,
                fixIncome: u.fixIncome
            }));

            overtimeHeaders = ['NIK', 'Name', 'Title', 'Date (DD/MM/YYYY)', 'Fix Income', 'Code Shift', 'Total Jam Lembur', '1st Hour', '1st Hour Amount', '2nd hour onward', '2nd Hour Amount', 'Total Overtime', 'Remarks'];
            overtimeRows = buildOvertimeDetailRowsFromUnique(otItems);
            renderOvertimeTable();
            if (typeof renderRevenueTable === 'function') renderRevenueTable();
            showToast(`Sync Backend berhasil: ${overtimeUniqueRows.length} karyawan unik di Unique Overview & ${otItems.length} baris di Preview Data Overtime (SUM Total Overtime -> Revenue)!`);
        }

        function triggerOvertimeExcelImport() {
            if (!ensureOvertimeLibraryRule()) return;
            const inp = document.getElementById('otExcelInput');
            if (inp) inp.click();
        }

        function initCustomOvertimeGrid() {
            if (!ensureOvertimeLibraryRule()) return;
            const rule = getActiveOvertimeRule();
            const cols = ['NAME', 'Date', 'Hours', rule.nominalCol || 'Nominal'];
            if (rule.filterCol) cols.push(rule.filterCol);
            overtimeHeaders = cols;
            overtimeRows = [cols.map((_, i) => (i === cols.indexOf(rule.filterCol) ? (rule.filterVal || '') : ''))];
            renderOvertimeTable();
        }

        function resetOvertimeTable() {
            overtimeHeaders = [];
            overtimeRows = [];
            overtimeUniqueRows = [];
            renderOvertimeTable();
            if (typeof renderRevenueTable === 'function') renderRevenueTable();
            showToast('Tabel Unique Overview & Preview Overtime di-reset.');
        }

        function addOvertimeColumn() {
            overtimeHeaders.push(`Kolom ${overtimeHeaders.length + 1}`);
            overtimeRows.forEach(r => r.push(''));
            renderOvertimeTable();
        }

        function renderOvertimeTable() {
            const thead = document.getElementById('otTableHead');
            const tbody = document.getElementById('otTableBody');
            const tfoot = document.getElementById('otTableFoot');
            const emptyZone = document.getElementById('otEmptyPasteZone');
            const tblWrap = document.getElementById('otDynamicTableWrap');
            const banner = document.getElementById('otActiveRuleBanner');
            const resetBtn = document.getElementById('otBtnResetTable');
            if (!tbody || !thead) return;

            const rule = getActiveOvertimeRule();
            const filterTxt = (rule.filterCol && rule.filterVal) ? ` | Filter: <strong>${rule.filterCol} = "${rule.filterVal}"</strong>` : '';
            if (banner) {
                banner.innerHTML = `
                    <div>
                        <i class="bi bi-cpu text-success me-1"></i>
                        <span class="text-muted">Acuan Hitung dari Library:</span>
                        ${rule.nominalCol ? `<strong class="text-dark">SUM Kolom [${rule.nominalCol}]</strong>${filterTxt}` : `<strong class="text-muted">Belum diset di Library (Auto-detect Nominal/Amount/Total)</strong>`}
                    </div>
                    ${overtimeHeaders.length ? `<button type="button" class="btn btn-sm btn-outline-secondary" style="font-size:10.5px; padding:1px 8px;" onclick="addOvertimeColumn()"><i class="bi bi-plus me-1"></i>Tambah Kolom</button>` : ''}
                `;
            }

            if (!overtimeHeaders.length) {
                if (emptyZone) emptyZone.style.display = 'block';
                if (tblWrap) tblWrap.style.display = 'none';
                if (resetBtn) resetBtn.style.display = 'none';
                document.getElementById('otRowCountBadge').textContent = '0 rows';
                renderOvertimePreview();
                return;
            }

            if (emptyZone) emptyZone.style.display = 'none';
            if (tblWrap) tblWrap.style.display = 'block';
            if (resetBtn) resetBtn.style.display = 'inline-flex';

            const sum = computeOvertimeSummary();
            if (overtimeUniqueRows.length) {
                thead.innerHTML = `
                    <tr>
                        <th style="width: 46px;">No</th>
                        <th style="width: 110px;">NIK</th>
                        <th style="text-align: left;">Name</th>
                        <th style="text-align: left;">Title</th>
                        <th style="width: 185px;">Date</th>
                        <th style="width: 170px; background:#ECFDF5; color:#0F766E;">Fix Income (Edit Manual)</th>
                    </tr>
                `;
                let totFix = 0;
                tbody.innerHTML = overtimeUniqueRows.map((u, ui) => {
                    totFix += Number(u.fixIncome) || 0;
                    return `
                        <tr>
                            <td class="excel-rownum">${ui + 1}</td>
                            <td class="font-monospace px-2">${String(u.nik || '').replace(/</g, '&lt;')}</td>
                            <td class="fw-semibold text-dark px-2">${String(u.name || '').replace(/</g, '&lt;')}</td>
                            <td class="text-muted px-2">${String(u.title || '').replace(/</g, '&lt;')}</td>
                            <td class="text-center px-2" style="font-size:11.5px;">${String(u.date || '').replace(/</g, '&lt;')}</td>
                            <td>
                                <input type="number" step="any" class="excel-cell-input num fw-bold" style="color:#0F766E;" value="${u.fixIncome}" oninput="updateUniqueFixIncome(${ui}, this.value)">
                            </td>
                        </tr>
                    `;
                }).join('');
                document.getElementById('otRowCountBadge').textContent = `${overtimeUniqueRows.length} unique`;
                tfoot.innerHTML = `
                    <tr>
                        <td colspan="5" class="text-end text-muted" style="font-size:11.5px; padding:8px 12px;">
                            TOTAL FIX INCOME (${overtimeUniqueRows.length} Karyawan Unik) &bull; SUM Acuan Preview: <strong class="text-dark">${sum.nomIdx >= 0 ? overtimeHeaders[sum.nomIdx] : 'Total Overtime'}</strong>
                        </td>
                        <td class="text-end fw-bold px-2" style="color:#0F766E;" id="otUniqueTotalFixCell">Rp ${fmtIdr(totFix)}</td>
                    </tr>
                `;
                renderOvertimePreview();
                return;
            }

            thead.innerHTML = `
                <tr>
                    <th style="width: 42px;">NO</th>
                    ${overtimeHeaders.map((h, ci) => `<th style="${ci === sum.nomIdx ? 'background:#ECFDF5; color:#0F766E;' : ''} padding:4px 6px;"><div class="d-flex align-items-center gap-1"><input type="text" class="excel-cell-input fw-bold" style="height:24px; padding:0 4px; font-size:11px; min-width:75px; color:${ci === sum.nomIdx ? '#0F766E' : '#334155'};" value="${String(h || '').replace(/"/g, '&quot;')}" oninput="overtimeHeaders[${ci}]=this.value; updateOvertimeTotals(); renderOvertimePreview()">${ci === sum.nomIdx ? '<span class="badge bg-success-subtle text-success" style="font-size:9px;">SUM</span>' : ''}</div></th>`).join('')}
                    <th style="width: 46px;">Aksi</th>
                </tr>
            `;

            tbody.innerHTML = overtimeRows.map((row, ri) => `
                <tr>
                    <td class="excel-rownum">${ri + 1}</td>
                    ${overtimeHeaders.map((_, ci) => {
                        const isNum = (ci === sum.nomIdx || ci === sum.hrsIdx);
                        const val = row[ci] ?? '';
                        return `<td><input type="text" class="excel-cell-input ${isNum ? 'num' : ''}" style="min-width:${ci === 0 ? '130px' : '82px'};" value="${String(val).replace(/"/g, '&quot;')}" oninput="overtimeRows[${ri}][${ci}]=this.value; updateOvertimeTotals(); renderOvertimePreview()" onpaste="handleOvertimePaste(event, ${ri}, ${ci})"></td>`;
                    }).join('')}
                    <td class="text-center">
                        <button type="button" class="btn-preview text-danger border-0" style="height:26px; padding:0 6px; font-size:11px; background:transparent;" onclick="deleteOvertimeRow(${ri})" title="Hapus baris">
                            <i class="bi bi-trash"></i>
                        </button>
                    </td>
                </tr>
            `).join('');

            document.getElementById('otRowCountBadge').textContent = `${overtimeRows.length} rows`;
            const filterTag = (sum.filterIdx >= 0 && sum.rule.filterVal) ? ` (${sum.rule.filterVal})` : '';
            tfoot.innerHTML = `
                <tr>
                    <td colspan="${overtimeHeaders.length + 2}" class="text-end" style="font-size:11.5px; padding:8px 12px;">
                        <span class="text-muted me-2">TOTAL SUM [${sum.nomIdx >= 0 ? overtimeHeaders[sum.nomIdx] : 'Nominal'}]${filterTag}:</span>
                        <span class="fw-bold" style="color:#0F766E;" id="otTotalNomCell">Rp ${fmtIdr(sum.totalNominal)}</span>
                    </td>
                </tr>
            `;
            renderOvertimePreview();
        }

        function updateOvertimeTotals() {
            const sum = computeOvertimeSummary();
            const nEl = document.getElementById('otTotalNomCell');
            if (nEl) nEl.textContent = 'Rp ' + fmtIdr(sum.totalNominal);
        }

        function renderOvertimePreview() {
            const wrap = document.getElementById('otPreviewWrap');
            const cntBadge = document.getElementById('otPreviewCountBadge');
            const badge = document.getElementById('otPreviewBadge');
            if (!wrap) return;

            if (overtimeMode === 'attach') {
                const rekap = Number(document.getElementById('otCustomRekapNominal')?.value || 0);
                if (!overtimeUploadedFile) {
                    cntBadge.textContent = '0 rows';
                    badge.textContent = rekap > 0 ? `Rekap: Rp ${fmtIdr(rekap)}` : 'No File';
                    wrap.innerHTML = `<div class="p-4 text-center text-muted" style="font-size:12px;">Belum ada file Overtime custom yang di-attach.</div>`;
                    return;
                }
                badge.textContent = overtimeUploadedFile.fileName;
                if (overtimeUploadedFile.kind === 'image') {
                    cntBadge.textContent = '1 gambar';
                    wrap.innerHTML = `<div class="p-4 text-center bg-light"><img src="${overtimeUploadedFile.dataUrl}" style="max-width:100%; max-height:480px; border-radius:10px; border:1px solid #E2E8F0;"></div>`;
                } else if (overtimeUploadedFile.kind === 'excel') {
                    cntBadge.textContent = `${overtimeUploadedFile.rows.length} rows`;
                    wrap.innerHTML = `<table class="lines-table"><thead id="otDynHead"></thead><tbody id="otDynBody"></tbody></table>`;
                    renderExcelPreviewTable(document.getElementById('otDynHead'), document.getElementById('otDynBody'), overtimeUploadedFile.headers, overtimeUploadedFile.rows.slice(0, 50), 0);
                } else {
                    cntBadge.textContent = '1 file';
                    wrap.innerHTML = `<div class="p-4 text-center text-dark small"><strong>${overtimeUploadedFile.fileName}</strong> siap dilampirkan.${rekap > 0 ? ` Rekap Nominal: <strong>Rp ${fmtIdr(rekap)}</strong>` : ''}</div>`;
                }
                return;
            }

            if (!overtimeHeaders.length) {
                cntBadge.textContent = '0 rows';
                badge.textContent = 'Belum ada data';
                wrap.innerHTML = `<div class="p-4 text-center text-muted" style="font-size:12px;">Belum ada data Overtime yang di-import atau di-paste.</div>`;
                return;
            }

            const sum = computeOvertimeSummary();
            const bodyRows = overtimeRows.slice(0, 200).map((r, i) => `
                <tr>
                    <td class="text-muted">${i + 1}</td>
                    ${overtimeHeaders.map((_, ci) => {
                        const val = r[ci] ?? '';
                        if (ci === sum.nomIdx) return `<td class="td-actual fw-bold">Rp ${fmtIdr(parseOvertimeNumber(val))}</td>`;
                        if (ci === sum.hrsIdx) return `<td class="td-num">${val || 0}</td>`;
                        return `<td>${String(val || '—').replace(/</g, '&lt;').replace(/>/g, '&gt;')}</td>`;
                    }).join('')}
                </tr>
            `).join('');

            cntBadge.textContent = `${overtimeRows.length} rows`;
            badge.textContent = `SUM ${sum.nomIdx >= 0 ? overtimeHeaders[sum.nomIdx] : 'Total Overtime'}: Rp ${fmtIdr(sum.totalNominal)}`;
            wrap.innerHTML = `
                <table class="lines-table">
                    <thead>
                        <tr>
                            <th>NO</th>
                            ${overtimeHeaders.map((h, ci) => `<th class="${ci === sum.nomIdx || ci === sum.hrsIdx ? 'th-num' : ''}" style="${ci === sum.nomIdx ? 'background:#ECFDF5; color:#0F766E;' : ''}">${String(h || '').replace(/</g, '&lt;').replace(/>/g, '&gt;')}${ci === sum.nomIdx ? ' <span class="badge bg-success-subtle text-success" style="font-size:9px;">SUM</span>' : ''}</th>`).join('')}
                        </tr>
                    </thead>
                    <tbody>${bodyRows}</tbody>
                    <tfoot>
                        <tr>
                            <td colspan="${overtimeHeaders.length + 1}" class="text-end" style="font-size:11.5px;">
                                <span class="text-muted me-2">TOTAL OVERTIME &rarr; REVENUE:</span>
                                <span class="td-actual fw-bold">Rp ${fmtIdr(sum.totalNominal)}</span>
                            </td>
                        </tr>
                    </tfoot>
                </table>
            `;
        }

        function addOvertimeRow() {
            if (!overtimeHeaders.length) {
                initCustomOvertimeGrid();
                return;
            }
            overtimeRows.push(overtimeHeaders.map(() => ''));
            renderOvertimeTable();
        }

        function deleteOvertimeRow(idx) {
            overtimeRows.splice(idx, 1);
            if (!overtimeRows.length) addOvertimeRow();
            else renderOvertimeTable();
        }

        function parseExcelClipboardTsv(text) {
            const rows = [];
            let curRow = [];
            let curVal = '';
            let inQuotes = false;
            const s = String(text || '').replace(/\r\n/g, '\n').replace(/\r/g, '\n');
            for (let i = 0; i < s.length; i++) {
                const ch = s[i];
                if (inQuotes) {
                    if (ch === '"' && s[i + 1] === '"') {
                        curVal += '"';
                        i++;
                    } else if (ch === '"') {
                        inQuotes = false;
                    } else {
                        curVal += ch;
                    }
                } else {
                    if (ch === '"') {
                        inQuotes = true;
                    } else if (ch === '\t') {
                        curRow.push(curVal.replace(/\s+/g, ' ').trim());
                        curVal = '';
                    } else if (ch === '\n') {
                        curRow.push(curVal.replace(/\s+/g, ' ').trim());
                        if (curRow.some(c => c !== '')) rows.push(curRow);
                        curRow = [];
                        curVal = '';
                    } else {
                        curVal += ch;
                    }
                }
            }
            curRow.push(curVal.replace(/\s+/g, ' ').trim());
            if (curRow.some(c => c !== '')) rows.push(curRow);
            return rows;
        }

        function handleOvertimePaste(e, startRow, startCol) {
            const text = (e.clipboardData || window.clipboardData).getData('text');
            if (!text || (!text.includes('\t') && !text.includes('\n'))) return;
            e.preventDefault();
            if (!ensureOvertimeLibraryRule()) return;
            const parsedRows = parseExcelClipboardTsv(text);
            if (!parsedRows.length) return;

            const isEmptyInit = !overtimeHeaders.length;
            const hdrIdx = isEmptyInit ? findOvertimeHeaderRowIndex(parsedRows) : 0;
            const firstCells = parsedRows[hdrIdx] || [];
            const looksLikeHeader = isEmptyInit || (startRow === 0 && startCol === 0 && firstCells.some(c => /\b(no\.?|nik|name|nama|nominal|amount|total|position|channel|date|status|remarks)\b/i.test(c)));
            if (looksLikeHeader) {
                let dataStartIdx = hdrIdx + 1;
                // Skip sub-header row kosong jika ada merge vertikal di Excel
                if (parsedRows[dataStartIdx]) {
                    const nextNonEmpty = parsedRows[dataStartIdx].filter(c => c !== '').length;
                    if (nextNonEmpty > 0 && nextNonEmpty < Math.max(3, Math.floor(firstCells.filter(Boolean).length / 2)) && !/^\d+$/.test(parsedRows[dataStartIdx][0] || '')) {
                        dataStartIdx++;
                    }
                }
                const sampleData = parsedRows.slice(dataStartIdx, dataStartIdx + 8);
                const maxC = Math.max(firstCells.length, ...sampleData.map(r => r.length));
                const resolvedHdr = [];
                for (let c = 0; c < maxC; c++) resolvedHdr.push(firstCells[c] || '');
                // Deteksi merge header 2 kolom (mis. Total Overtime -> kolom kiri Rp., kolom kanan angka)
                for (let c = 1; c < maxC; c++) {
                    if (!resolvedHdr[c] && resolvedHdr[c - 1]) {
                        const prevIsCurr = sampleData.some(r => /^rp\.?$/i.test(String(r[c - 1] || '').trim()));
                        const curIsNum = sampleData.some(r => /\d/.test(String(r[c] || '')));
                        if (prevIsCurr && curIsNum) {
                            resolvedHdr[c] = resolvedHdr[c - 1];
                            resolvedHdr[c - 1] = `${resolvedHdr[c - 1]} (Curr)`;
                        }
                    }
                }
                const hasNoCol = /^(no\.?|#)$/i.test(resolvedHdr[0] || '');
                overtimeHeaders = (hasNoCol ? resolvedHdr.slice(1) : resolvedHdr).map((h, i) => h || `Kolom ${i + 1}`);
                overtimeRows = parsedRows.slice(dataStartIdx).map(cells => {
                    const rowCells = hasNoCol ? cells.slice(1) : cells;
                    return overtimeHeaders.map((_, ci) => rowCells[ci] ?? '');
                });
                if (!overtimeRows.length) overtimeRows.push(overtimeHeaders.map(() => ''));
                extractUniqueOverviewFromTable();
                renderOvertimeTable();
                if (typeof renderRevenueTable === 'function') renderRevenueTable();
                showToast(`Format tabel Overtime (${overtimeHeaders.length} kolom, ${overtimeRows.length} baris) di-paste dari Excel`);
                return;
            }

            for (let i = 0; i < parsedRows.length; i++) {
                const tr = startRow + i;
                while (overtimeRows.length <= tr) {
                    overtimeRows.push(overtimeHeaders.map(() => ''));
                }
                parsedRows[i].forEach((val, cOff) => {
                    const tc = startCol + cOff;
                    if (tc < overtimeHeaders.length) {
                        overtimeRows[tr][tc] = val;
                    }
                });
            }
            renderOvertimeTable();
            if (typeof renderRevenueTable === 'function') renderRevenueTable();
            showToast('Data Overtime berhasil di-paste dari Excel');
        }

        function findOvertimeHeaderRowIndex(allRows) {
            let bestIdx = 0;
            let bestScore = -1;
            const limit = Math.min(allRows.length, 25);
            const kwRe = /^(no\.?|#|nik|employee\s*id|name|nama|title|position|date|tanggal|shift|code\s*shift|hours|jam|amount|nominal|total(\s*overtime)?|fix\s*income|remarks)$/i;
            for (let r = 0; r < limit; r++) {
                const row = allRows[r] || [];
                const nonEmpty = row.filter(c => String(c ?? '').trim() !== '');
                if (nonEmpty.length < 3) continue;
                let score = nonEmpty.length;
                nonEmpty.forEach(c => {
                    const txt = String(c).replace(/\s+/g, ' ').trim();
                    if (kwRe.test(txt) || /(total\s*overtime|nominal|amount|date|name|nik|remarks)/i.test(txt)) {
                        score += 5;
                    }
                });
                if (score > bestScore) {
                    bestScore = score;
                    bestIdx = r;
                }
            }
            return bestIdx;
        }

        function importOvertimeExcel(input) {
            if (!input.files || !input.files[0]) return;
            if (!ensureOvertimeLibraryRule()) { input.value = ''; return; }
            const file = input.files[0];
            if (typeof XLSX === 'undefined') return;
            const reader = new FileReader();
            reader.onload = ev => {
                const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
                const ws = wb.Sheets[wb.SheetNames[0]];
                const allRows = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: '' });
                if (!allRows.length) { input.value = ''; return; }

                const hdrIdx = findOvertimeHeaderRowIndex(allRows);
                const merges = ws['!merges'] || [];
                let dataStartIdx = hdrIdx + 1;

                // Bangun header dengan memperhitungkan Merge & Cell (misal Total Overtime span 2 kolom: Rp. + angka)
                const rawHdrRow = (allRows[hdrIdx] || []).map(h => String(h || '').replace(/\s+/g, ' ').trim());
                let maxCol = rawHdrRow.length;
                merges.forEach(m => {
                    if (m.s.r <= hdrIdx && m.e.r >= hdrIdx) {
                        if (m.e.r + 1 > dataStartIdx) dataStartIdx = m.e.r + 1;
                        if (m.e.c + 1 > maxCol) maxCol = m.e.c + 1;
                    }
                });

                const sampleDataRows = allRows.slice(dataStartIdx).filter(r => r && r.some(c => String(c ?? '').trim() !== '')).slice(0, 8);
                const resolvedHdr = [];
                for (let c = 0; c < maxCol; c++) resolvedHdr.push(rawHdrRow[c] || '');

                merges.forEach(m => {
                    if (m.s.r <= hdrIdx && m.e.r >= hdrIdx) {
                        const baseText = String((allRows[m.s.r] && allRows[m.s.r][m.s.c]) || '').replace(/\s+/g, ' ').trim();
                        if (!baseText) return;
                        if (m.e.c > m.s.c) {
                            // Cek apakah kolom pertama berisi "Rp." dan kolom kedua berisi nominal angka
                            const firstIsCurr = sampleDataRows.some(r => /^rp\.?$/i.test(String(r[m.s.c] || '').trim()));
                            const secondIsNum = sampleDataRows.some(r => /\d/.test(String(r[m.s.c + 1] || '')));
                            if (firstIsCurr && secondIsNum) {
                                resolvedHdr[m.s.c] = `${baseText} (Curr)`;
                                resolvedHdr[m.s.c + 1] = baseText;
                            } else {
                                for (let cc = m.s.c; cc <= m.e.c; cc++) resolvedHdr[cc] = baseText;
                            }
                        } else {
                            resolvedHdr[m.s.c] = baseText;
                        }
                    }
                });

                const dataRows = allRows.slice(dataStartIdx).filter(r => r && r.some(c => String(c ?? '').trim() !== ''));
                const hasNoCol = /^(no\.?|#)$/i.test(resolvedHdr[0] || '');
                overtimeHeaders = (hasNoCol ? resolvedHdr.slice(1) : resolvedHdr).map((h, i) => h || `Kolom ${i + 1}`);
                overtimeRows = dataRows.map(r => {
                    const cells = hasNoCol ? r.slice(1) : r;
                    return overtimeHeaders.map((_, ci) => String(cells[ci] ?? '').trim());
                });
                if (!overtimeRows.length) overtimeRows.push(overtimeHeaders.map(() => ''));
                extractUniqueOverviewFromTable();
                renderOvertimeTable();
                if (typeof renderRevenueTable === 'function') renderRevenueTable();
                showToast(`File "${file.name}" (Header baris ${hdrIdx + 1}, ${overtimeHeaders.length} kolom, ${overtimeRows.length} baris) di-import & di-sum ke Revenue!`);
                input.value = '';
            };
            reader.readAsArrayBuffer(file);
        }

        function clearOvertimeFile() {
            overtimeUploadedFile = null;
            const inp = document.getElementById('otAttachInput');
            if (inp) inp.value = '';
            document.getElementById('otUploadResult').style.display = 'none';
            document.getElementById('otBtnClearFile').style.display = 'none';
            renderOvertimePreview();
            showToast('File Overtime berhasil dihapus');
        }

        function handleOvertimeFileUpload(input) {
            if (!input.files || !input.files[0]) return;
            const file = input.files[0];
            const ext = file.name.split('.').pop().toLowerCase();
            const res = document.getElementById('otUploadResult');
            res.style.display = 'block';
            res.innerHTML = `<div class="alert alert-success py-2 px-3 mb-0" style="font-size:12.5px;"><i class="bi bi-check-circle-fill me-2"></i><strong>${file.name}</strong> berhasil di-attach.</div>`;
            document.getElementById('otBtnClearFile').style.display = 'inline-flex';

            if (['png', 'jpg', 'jpeg', 'webp', 'gif'].includes(ext)) {
                const reader = new FileReader();
                reader.onload = ev => {
                    overtimeUploadedFile = { fileName: file.name, kind: 'image', dataUrl: ev.target.result };
                    renderOvertimePreview();
                };
                reader.readAsDataURL(file);
            } else if (['xlsx', 'xls', 'csv'].includes(ext) && typeof XLSX !== 'undefined') {
                const reader = new FileReader();
                reader.onload = ev => {
                    const wb = XLSX.read(new Uint8Array(ev.target.result), { type: 'array' });
                    const ws = wb.Sheets[wb.SheetNames[0]];
                    const raw = XLSX.utils.sheet_to_json(ws, { header: 1, raw: false, defval: '' }).filter(r => r && r.some(c => String(c).trim() !== ''));
                    overtimeUploadedFile = { fileName: file.name, kind: 'excel', headers: raw[0] || ['Data'], rows: raw.slice(1) };
                    renderOvertimePreview();
                };
                reader.readAsArrayBuffer(file);
            } else {
                overtimeUploadedFile = { fileName: file.name, kind: 'file' };
                renderOvertimePreview();
            }
            input.value = '';
        }

        /* =========================================================
           INIT
        ========================================================= */
        syncMetaFromCorrespondence(PROJECTS[state.projectIndex].code);
        renderMetaFields();
        renderLinesTable();
        renderInputSubTabBar();
        renderHcTable();
        renderTelcoTable();
        renderWabaTable();
        renderLibFields();
        renderLibraryTable();
        renderSupportMasterTable();
        switchBakTab('input');
    </script>
</body>
</html>
