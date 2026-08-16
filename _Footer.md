<div align="center" style="margin-top: 10px; font-family: sans-serif; color: #666;">
  <img width="452" height="86" alt="页脚标识" src="https://github.com/user-attachments/assets/f83fbaac-2248-41fe-88d3-e5af03992e6a" />
  <br />
  <i> - 我也是有底线的！有意见你看看张卡斯！- </i>
  <br /><br />
  <span id="runningDays" style="font-size: 14px; background: #f0f0f0; padding: 4px 12px; border-radius: 12px;">
    此 Wiki 已运行 <strong id="daysCount">--</strong> 天
  </span>
</div>

<script>
  const startDate = new Date(2024, 0, 1);
  function updateDays() {
    const now = new Date();
    const diffMs = now - startDate;
    const diffDays = Math.floor(diffMs / (1000 * 60 * 60 * 24));
    document.getElementById('daysCount').textContent = diffDays >= 0 ? diffDays : 0;
  }
  updateDays();
</script>