#+BEGIN_SRC emacs-lisp :results raw
  (let* ((start (date-to-time "2026-08-16"))
         (now (current-time))
         (diff (floor (/ (time-to-seconds (time-subtract now start)) 86400)))
         (days (max diff 0)))
    (format
     "<div align=\"center\" style=\"margin-top:10px;font-family:sans-serif;color:#666;\">
  <img width=\"452\" height=\"86\" alt=\"页脚标识\" src=\"https://github.com/user-attachments/assets/f83fbaac-2248-41fe-88d3-e5af03992e6a\" />
  <br />
  <i> - 我也是有底线的！有意见你看看张卡斯！- </i>
  <br /><br />
  此 Wiki 已运行 <strong>%d</strong> 天
</div>"
     days))
#+END_SRC