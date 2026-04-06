\documentclass[10pt, t, aspectratio=169]{beamer}

% --- UNIVERSAL PREAMBLE BLOCK ---
\usepackage{fontspec}
\usepackage[traditional, bidi=basic, provide=*]{babel}

\babelprovide[import, onchar=ids fonts]{chinese-traditional}
\babelprovide[import, onchar=ids fonts]{english}

% Set default font to Sans Serif (Noto Sans CJK TC for Chinese)
\babelfont{rm}{Noto Sans}
\babelfont[chinese-traditional]{rm}{Noto Sans CJK TC}

\usepackage{enumitem}
\setlist[itemize]{label=\textbullet}
% --- END PREAMBLE ---

% Beamer Theme Settings
\usetheme{Madrid}
\usecolortheme{whale}

% Custom Colors
\definecolor{mainblue}{RGB}{0, 51, 102}
\setbeamercolor{titlelike}{bg=mainblue, fg=white}
\setbeamercolor{structured}{fg=mainblue}

% Title Page Information
\title{後慈湖｜離園人數控管系統操作教學}
\subtitle{即時掌握場內人數，維持優質參觀環境}
\author{現場工作人員與老師培訓指南}
\date{\today}

\begin{document}

% Slide 1: Title
\begin{frame}
    \titlepage
\end{frame}

% Slide 2: 系統目的與重要性
\begin{frame}{為什麼要使用此系統？}
    \begin{columns}
        \begin{column}{0.6\textwidth}
            \begin{itemize}[label=\checkmark]
                \item \textbf{精準控管}：即時計算「總入園」減去「總離園」人數。
                \item \textbf{流量管制}：避免園區過度擁擠，確保遊客安全。
                \item \textbf{即時連動}：數據與入口驗票系統同步，作為放行依據。
            \end{itemize}
        \end{column}
        \begin{column}{0.4\textwidth}
            \centering
            \framebox{\parbox{0.8\textwidth}{\centering
                \vspace{1cm}
                \textbf{數據管理鏡像} \\
                \small\textit{同步入口數據}
                \vspace{1cm}
            }}
        \end{column}
    \end{columns}
    \vfill
    \begin{block}{演講備註}
        這套系統是為了讓前後門數據同步，確保園區內始終維持在安全的人數範圍內。
    \end{block}
\end{frame}

% Slide 3: 介面功能概覽
\begin{frame}{網頁介面功能說明}
    \begin{itemize}
        \item \textbf{數據顯示區}：最上方的大數字，代表目前場內剩餘人數。
        \item \textbf{操作按鈕區}：
            \begin{itemize}
                \item \color{blue}[ ➕ 5 ] \color{black}：團體、接駁車離開時使用。
                \item \color{blue}[ ➕ 1 ] \color{black}：散客、個別遊客離開時使用。
            \end{itemize}
        \item \textbf{確認送出區}：最下方的橘色/藍色長條按鈕。
    \end{itemize}
    \begin{block}{演講備註}
        畫面上半部是「看」數據，下半部是「輸入」數據，結構非常簡單直覺。
    \end{block}
\end{frame}

% Slide 4: 操作三步驟 (1/2)
\begin{frame}{操作步驟：步驟一與步驟二}
    \begin{enumerate}
        \item \textbf{觀察與登記}
            \begin{itemize}
                \item 當看到有人離開園區（車行或步行）時，點擊對應人數。
                \item 接駁車發車建議按 4 次 [ +5 ]（若為 20 人座）。
            \end{itemize}
        \item \textbf{修正錯誤}
            \begin{itemize}
                \item 若點太快多按了，請點擊 \textbf{[ ✏️ 扣回 1 人 ]}。
                \item 修正後請確認畫面上的「待送出數字」是否正確。
            \end{itemize}
    \end{enumerate}
\end{frame}

% Slide 5: 操作三步驟 (2/2)
\begin{frame}{操作步驟：步驟三（最關鍵！）}
    \centering
    \Large \textbf{步驟三：按下 [ 📤 確認送出數據 ]}
    \vspace{0.5cm}
    \begin{alertblock}{重要注意事項}
        \begin{itemize}
            \item 若未按下「確認送出」，數據僅會停留在您的手機畫面。
            \item 後台系統不會更新，將導致人數統計誤差。
        \end{itemize}
    \end{alertblock}
    \vfill
    \begin{block}{演講備註}
        請大家養成習慣：按完人數 $\rightarrow$ 檢查一下 $\rightarrow$ 按下確認。看到成功提示才算完成。
    \end{block}
\end{frame}

% Slide 6: 常見問題與解決
\begin{frame}{常見 Q\&A 與注意事項}
    \begin{description}
        \item[Q：網路訊號不好怎麼辦？] \hfill \\ A：請先記下人數，移動至收訊較佳處再開啟網頁並送出。
        \item[Q：如果數字與現場明顯不符？] \hfill \\ A：請即刻聯繫總控中心（辦公室），要求手動校正系統底數。
    \end{description}
    \vfill
    \begin{exampleblock}{技巧分享：加入主螢幕}
        建議老師們將網頁「加入手機主螢幕捷徑」，就像 App 一樣隨開隨用，不用每次找網址。
    \end{exampleblock}
\end{frame}

% Slide 7: 結語
\begin{frame}
    \centering
    \Huge \color{mainblue} 感謝您的協助與辛勞！ \\
    \vspace{1cm}
    \Large \color{black} 準確的人數統計 \\ 是後慈湖安全管理的第一步。
\end{frame}

\end{document}


