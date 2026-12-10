---
layout: page
permalink: /neurips-2026-sydney-workshops/
title: NeurIPS 2026 Sydney Workshops
description: NeurIPS 2026 시드니 워크샵(12/11–12) 중 인과·바이오·태뷸러·Interpretability·Uncertainty·시계열 관련 워크샵의 연사와 oral/spotlight 논문 정리.
nav: false
---

<p><a href="{{ '/assets/html/neurips-2026-sydney-workshops.html' | relative_url }}" target="_blank" rel="noopener">새 탭에서 전체 화면으로 보기 ↗</a></p>

<iframe
  id="neurips-sydney-ws"
  src="{{ '/assets/html/neurips-2026-sydney-workshops.html' | relative_url }}"
  title="NeurIPS 2026 Sydney Workshops"
  style="display: block; width: 100%; height: 80vh; border: 0; border-radius: 8px"
></iframe>

<script>
  // Same-origin embed: mirror the site's light/dark theme into the iframe and grow it to its content height.
  (function () {
    const frame = document.getElementById("neurips-sydney-ws");
    frame.addEventListener("load", function () {
      const doc = frame.contentDocument;
      if (!doc || !doc.body) return;
      const syncTheme = function () {
        const theme = document.documentElement.getAttribute("data-theme");
        if (theme) doc.documentElement.setAttribute("data-theme", theme);
      };
      const fit = function () {
        frame.style.height = Math.ceil(doc.body.getBoundingClientRect().height) + "px";
      };
      syncTheme();
      new MutationObserver(syncTheme).observe(document.documentElement, { attributes: true, attributeFilter: ["data-theme"] });
      new ResizeObserver(fit).observe(doc.body);
      fit();
    });
  })();
</script>
