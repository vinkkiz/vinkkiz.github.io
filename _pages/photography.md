---
layout: page
title: photography
permalink: /photography/
# description: Humanities and landscape photography.
nav: true
nav_order: 4
---

You can explore more of my photography work [here](https://www.instagram.com/vinkkiz.photo/).

---

### Exhibitions & Updates

* **Elements Exhibition (2 works)** *(Upcoming)* — [*The Glasgow Gallery of Photography*](https://www.glasgowgalleryofphotography.com/), Glasgow, UK (7–30 Jan 2027)

* [**ACTION! Exhibition (1 work)**](https://www.glasgowgalleryofphotography.com/exhibitions2026/action) — [*The Glasgow Gallery of Photography*](https://www.glasgowgalleryofphotography.com/), Glasgow, UK (4-28 Nov, 2026) 

---

### Selected Works

<div id="exhibition-gallery" class="row mt-3" style="display: flex; align-items: flex-start; gap: 16px;">
    <div class="gallery-item" style="min-width: 0; cursor: zoom-in;">
        {% include figure.liquid loading="eager" path="assets/img/glasgow-elements-exhibition-1.jpg" title="Elements-1" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Selected for <a href="https://www.glasgowgalleryofphotography.com/" target="_blank" rel="noopener noreferrer"><em>The Glasgow Gallery of Photography (Elements)</em></a>.
        </div>
    </div>
    <div class="gallery-item" style="min-width: 0; cursor: zoom-in;">
        {% include figure.liquid loading="eager" path="assets/img/glasgow-elements-exhibition-2.jpg" title="Elements-2" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Selected for <a href="https://www.glasgowgalleryofphotography.com/" target="_blank" rel="noopener noreferrer"><em>The Glasgow Gallery of Photography (Elements)</em></a>.
        </div>
    </div>
    <div class="gallery-item" style="min-width: 0; cursor: zoom-in;">
        {% include figure.liquid loading="eager" path="assets/img/glasgow-action-exhibition.jpg" title="Action" class="img-fluid rounded z-depth-1" %}
        <div class="caption">
            Exhibited at <a href="https://www.glasgowgalleryofphotography.com/exhibitions2026/action" target="_blank" rel="noopener noreferrer"><em>The Glasgow Gallery of Photography (ACTION!)</em></a>.
        </div>
    </div>
</div>

<style>
  #gallery-lightbox {
    display: flex;
    position: fixed;
    inset: 0;
    z-index: 9999;
    background: rgba(255, 255, 255, 0.94);
    backdrop-filter: blur(6px);
    -webkit-backdrop-filter: blur(6px);
    align-items: center;
    justify-content: center;
    user-select: none;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease;
  }
  #gallery-lightbox.is-open {
    opacity: 1;
    pointer-events: auto;
  }
  #lb-content {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    max-width: 82vw;
    padding: 36px 0;
    transform: scale(0.92);
    transition: transform 0.28s cubic-bezier(0.2, 0.8, 0.2, 1);
  }
  #gallery-lightbox.is-open #lb-content {
    transform: scale(1);
  }
  #lb-img {
    max-width: 80vw;
    max-height: 80vh;
    object-fit: contain;
    border-radius: 4px;
    box-shadow: 0 12px 36px rgba(0, 0, 0, 0.12);
    transition: opacity 0.18s ease;
  }
  #lb-caption {
    color: #333333;
    margin-top: 16px;
    font-size: 0.92rem;
    text-align: center;
  }
  #lb-caption,
  #lb-caption a,
  #lb-caption a em {
    color: #222222 !important;
    text-decoration: none !important;
  }
  #lb-caption a {
    border-bottom: 1px solid rgba(0, 0, 0, 0.35);
    padding-bottom: 1px;
    transition: opacity 0.2s ease;
  }
  #lb-caption a:hover {
    opacity: 0.65;
  }
  .lb-nav-btn {
    position: absolute;
    background: rgba(0, 0, 0, 0.05);
    border: none;
    color: #222;
    font-size: 26px;
    width: 46px;
    height: 46px;
    border-radius: 50%;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: background 0.2s ease, transform 0.15s ease;
  }
  .lb-nav-btn:hover {
    background: rgba(0, 0, 0, 0.12);
  }
  .lb-nav-btn:active {
    transform: scale(0.95);
  }
  
  /* Responsive photography gallery */
    @media screen and (max-width: 767px) {
        #gallery-lightbox .lb-nav-btn {
            display: none;
        }

        #lb-content {
            max-width: 92vw;
            touch-action: pan-y pinch-zoom;
        }

        #lb-img {
            max-width: 92vw;
            max-height: 75vh;
        }

        #lb-caption {
            padding: 0 12px;
            font-size: 0.85rem;
        }
        #exhibition-gallery {
            flex-direction: column;
            gap: 24px !important;
            margin-left: 0;
            margin-right: 0;
        }

        #exhibition-gallery .gallery-item {
            flex: none !important;
            width: 100%;
        }

        #exhibition-gallery .gallery-item img {
            width: 100%;
            height: auto;
        }
    }
</style>

<div id="gallery-lightbox">
    <button id="lb-close" aria-label="Close" style="position: absolute; top: 20px; right: 28px; background: none; border: none; color: #333; font-size: 32px; cursor: pointer; line-height: 1;">&times;</button>
    <button id="lb-prev" class="lb-nav-btn" aria-label="Previous" style="left: 24px;">&#8249;</button>
    <div id="lb-content">
        <img id="lb-img" src="" alt="">
        <div id="lb-caption"></div>
    </div>
    <button id="lb-next" class="lb-nav-btn" aria-label="Next" style="right: 24px;">&#8250;</button>
</div>

<script>
document.addEventListener("DOMContentLoaded", function() {
    const items = Array.from(document.querySelectorAll("#exhibition-gallery .gallery-item"));
    const images = items.map(item => item.querySelector("img"));
    const captions = items.map(item => item.querySelector(".caption").innerHTML);

    // 1. 保持三张照片等高齐平
    items.forEach((item, idx) => {
        const img = images[idx];
        const setRatio = () => {
            if (img.naturalWidth && img.naturalHeight) {
                item.style.flex = (img.naturalWidth / img.naturalHeight).toString();
            }
        };
        if (img.complete) setRatio();
        else img.addEventListener("load", setRatio);
    });

    // 2. 丝滑放大动效 + 稳定左右切换
    const lightbox = document.getElementById("gallery-lightbox");
    const lbImg = document.getElementById("lb-img");
    const lbCaption = document.getElementById("lb-caption");
    let currentIndex = 0;

    function openLightbox(index) {
        currentIndex = (index + images.length) % images.length;
        lbImg.src = images[currentIndex].src;
        lbCaption.innerHTML = captions[currentIndex];
        lightbox.classList.add("is-open");
    }

    function switchImage(index) {
        currentIndex = (index + images.length) % images.length;
        lbImg.style.opacity = "0.25";
        setTimeout(() => {
            lbImg.src = images[currentIndex].src;
            lbCaption.innerHTML = captions[currentIndex];
            lbImg.style.opacity = "1";
        }, 120);
    }

    function closeLightbox() {
        lightbox.classList.remove("is-open");
    }

    // Mobile swipe navigation
    let touchStartX = 0;
    let touchStartY = 0;

    lightbox.addEventListener("touchstart", (e) => {
        if (e.touches.length !== 1) return;
        touchStartX = e.touches[0].clientX;
        touchStartY = e.touches[0].clientY;
    }, { passive: true });

    lightbox.addEventListener("touchend", (e) => {
        const deltaX = e.changedTouches[0].clientX - touchStartX;
        const deltaY = e.changedTouches[0].clientY - touchStartY;

        if (Math.abs(deltaX) > 50 &&
            Math.abs(deltaX) > Math.abs(deltaY)) {
            if (deltaX < 0) {
                switchImage(currentIndex + 1);
            } else {
                switchImage(currentIndex - 1);
            }
        }
    }, { passive: true });

    items.forEach((item, idx) => {
        item.querySelector("img").addEventListener("click", (e) => {
            e.stopPropagation();
            openLightbox(idx);
        });
    });

    document.getElementById("lb-prev").addEventListener("click", (e) => {
        e.stopPropagation();
        switchImage(currentIndex - 1);
    });

    document.getElementById("lb-next").addEventListener("click", (e) => {
        e.stopPropagation();
        switchImage(currentIndex + 1);
    });

    document.getElementById("lb-close").addEventListener("click", closeLightbox);
    lightbox.addEventListener("click", (e) => {
        if (e.target === lightbox) closeLightbox();
    });

    document.addEventListener("keydown", (e) => {
        if (!lightbox.classList.contains("is-open")) return;
        if (e.key === "ArrowLeft") switchImage(currentIndex - 1);
        if (e.key === "ArrowRight") switchImage(currentIndex + 1);
        if (e.key === "Escape") closeLightbox();
    });
});
</script>