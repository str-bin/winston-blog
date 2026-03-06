---
title: '前端图片优化完全指南'
description: '掌握图片格式选择、懒加载、响应式图片和 CDN 优化，提升页面加载性能'
pubDate: '2024-02-15T00:00:00Z'
tags: ['性能']
---

# 前端图片优化完全指南

图片通常是网页中最大的资源，占用带宽和加载时间。通过合理的图片优化，可以显著提升页面性能，改善用户体验。

## 图片格式选择

### 常见图片格式对比

```javascript
const imageFormats = {
    // JPEG
    jpeg: {
        extension: ['.jpg', '.jpeg'],
        useCases: ['照片', '复杂图像', '颜色丰富的图片'],
        pros: [
            '文件体积小',
            '兼容性最好',
            '支持渐进式加载'
        ],
        cons: [
            '不支持透明',
            '有损压缩',
            '不支持动画'
        ]
    },
    
    // PNG
    png: {
        extension: ['.png'],
        useCases: ['图标', 'Logo', '需要透明背景', '文字图像'],
        pros: [
            '无损压缩',
            '支持透明',
            '支持动画 (APNG)'
        ],
        cons: [
            '文件较大',
            '不适合照片'
        ]
    },
    
    // WebP
    webp: {
        extension: ['.webp'],
        useCases: ['通用场景', 'Web 应用'],
        pros: [
            '比 JPEG 小 25-35%',
            '比 PNG 小 26%',
            '支持透明',
            '支持动画'
        ],
        cons: [
            '旧浏览器不支持',
            '编码时间较长'
        ]
    },
    
    // AVIF
    avif: {
        extension: ['.avif'],
        useCases: ['高质量图片', '需要极致压缩'],
        pros: [
            '比 WebP 小 50%',
            '支持 HDR',
            '支持透明',
            '支持动画'
        ],
        cons: [
            '浏览器支持有限',
            '编码速度慢'
        ]
    },
    
    // SVG
    svg: {
        extension: ['.svg'],
        useCases: ['图标', 'Logo', '简单图形'],
        pros: [
            '矢量无损缩放',
            '文件极小',
            '可编程',
            '支持动画'
        ],
        cons: [
            '不适合复杂图像',
            '渲染性能'
        ]
    }
};
```

### 格式选择决策树

```javascript
// 图片格式选择逻辑
function chooseImageFormat(imageType, requirements) {
    const { hasTransparency, isComplex, needsAnimation } = requirements;
    
    if (needsAnimation) {
        return 'GIF';
    }
    
    if (hasTransparency) {
        if (isComplex) return 'PNG';
        return 'WebP';
    }
    
    if (isComplex) {
        if (browserSupport.avif) return 'AVIF';
        if (browserSupport.webp) return 'WebP';
        return 'JPEG';
    }
    
    return 'WebP';
}

// 现代图片格式支持检测
const browserSupport = {
    webp: (() => {
        const elem = document.createElement('canvas');
        return elem.toDataURL('image/webp').startsWith('data:image/webp');
    })(),
    
    avif: async () => {
        const avifData = 'data:image/avif;base64,AAAAIGZ0eXBhdmlmAAAAAGF2aWZtaWYxbWlhZk1BMUIAAADybWV0YQAAAAAAAAAoaGRscgAAAAAAAAAAcGljdAAAAAAAAAAAAAAAAGxpYmF2aWYAAAAADnBpdG0AAAAAAAEAAAAeaWxvYwAAAOEAAAB2EAAEAAIAAABFAAABpgAAAF3AAAATgAAA7oAAAAmsAAABGAAAATgAAAEgAAABJAAABFAAAAaAAAAGAAAABtaWRib29sAQAAA4BtcXYyYQAAGvSZAAAEiGRBVFRBV0VHXWhrZUBt0oHJYW1vb2FzZXUrTWdmOEVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVV';
};
```

## 图片压缩工具

### 使用 Sharp 进行 Node.js 图片处理

```javascript
const sharp = require('sharp');
const fs = require('fs');
const path = require('path');

// 批量压缩图片
async function optimizeImages(inputDir, outputDir) {
    const files = fs.readdirSync(inputDir);
    
    for (const file of files) {
        const inputPath = path.join(inputDir, file);
        const outputPath = path.join(outputDir, file);
        
        const ext = path.extname(file).toLowerCase();
        
        if (['.jpg', '.jpeg'].includes(ext)) {
            await sharp(inputPath)
                .jpeg({ quality: 80, progressive: true })
                .toFile(outputPath);
        } else if (ext === '.png') {
            await sharp(inputPath)
                .png({ compressionLevel: 9, palette: true })
                .toFile(outputPath);
        } else if (ext === '.webp') {
            await sharp(inputPath)
                .webp({ quality: 80 })
                .toFile(outputPath);
        }
        
        console.log(`Optimized: ${file}`);
    }
}

// 生成 WebP 版本
async function generateWebP(inputPath, outputPath, options = {}) {
    const { width, quality = 80 } = options;
    
    let pipeline = sharp(inputPath);
    
    if (width) {
        pipeline = pipeline.resize(width);
    }
    
    await pipeline
        .webp({ quality })
        .toFile(outputPath);
}

// 生成响应式图片
async function generateResponsiveImages(inputPath, outputDir) {
    const sizes = [320, 640, 960, 1280, 1920];
    const baseName = path.basename(inputPath, path.extname(inputPath));
    
    for (const size of sizes) {
        const outputPath = path.join(outputDir, `${baseName}-${size}.webp`);
        await sharp(inputPath)
            .resize(size)
            .webp({ quality: 80 })
            .toFile(outputPath);
    }
}
```

## 响应式图片

### srcset 和 sizes 属性

```html
<!-- 响应式图片 -->
<img 
    src="image-800.jpg"
    srcset="
        image-320.jpg 320w,
        image-640.jpg 640w,
        image-960.jpg 960w,
        image-1280.jpg 1280w,
        image-1920.jpg 1920w
    "
    sizes="
        (max-width: 320px) 280px,
        (max-width: 640px) 560px,
        (max-width: 960px) 920px,
        (max-width: 1280px) 1200px,
        1920px
    "
    alt="响应式图片示例"
    loading="lazy"
>

<!-- 使用 picture 元素 -->
<picture>
    <!-- AVIF 支持 -->
    <source 
        srcset="image.avif" 
        type="image/avif"
    >
    <!-- WebP 支持 -->
    <source 
        srcset="image.webp" 
        type="image/webp"
    >
    <!-- 后备方案 -->
    <img 
        src="image.jpg" 
        alt="图片描述"
        loading="lazy"
    >
</picture>
```

### CSS 响应式图片

```css
/* 使用 CSS 实现响应式 */
.responsive-image {
    max-width: 100%;
    height: auto;
    src: url('image-320.jpg'); /* 后备 */
}

/* 媒体查询切换 */
.hero-image {
    background-image: url('image-320.jpg');
}

@media (min-width: 640px) {
    .hero-image {
        background-image: url('image-640.jpg');
    }
}

@media (min-width: 960px) {
    .hero-image {
        background-image: url('image-960.jpg');
    }
}

/* DPR 响应式 */
.retina-image {
    background-image: url('image-2x.jpg');
}

@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
    .retina-image {
        background-image: url('image-3x.jpg');
    }
}
```

## 图片懒加载

### 原生懒加载

```html
<!-- 浏览器原生懒加载 -->
<img src="placeholder.jpg" data-src="real-image.jpg" loading="lazy" alt="">

<!-- 预加载关键图片 -->
<img src="hero.jpg" loading="eager" alt="">

<!-- 懒加载 CSS 背景图 -->
<div class="lazy-bg" data-bg="background.jpg"></div>
```

### Intersection Observer 实现

```javascript
// 懒加载图片
class LazyImage {
    constructor(selector) {
        this.images = document.querySelectorAll(selector);
        this.init();
    }
    
    init() {
        const observer = new IntersectionObserver(
            (entries) => this.handleIntersection(entries),
            {
                rootMargin: '50px',
                threshold: 0.01
            }
        );
        
        this.images.forEach(img => {
            observer.observe(img);
        });
    }
    
    handleIntersection(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const img = entry.target;
                const src = img.dataset.src;
                
                if (src) {
                    img.src = src;
                    img.removeAttribute('data-src');
                    
                    img.onload = () => img.classList.add('loaded');
                }
                
                observer.unobserve(img);
            }
        });
    }
}

// 使用
new LazyImage('img[data-src]');

// CSS 动画
const style = document.createElement('style');
style.textContent = `
    img[data-src] {
        opacity: 0;
        transition: opacity 0.3s ease-in;
    }
    img.loaded {
        opacity: 1;
    }
`;
document.head.appendChild(style);
```

### 虚拟列表中的图片

```javascript
// 虚拟列表中的图片加载
class VirtualImageLoader {
    constructor(container, getImages, renderItem) {
        this.container = container;
        this.getImages = getImages;
        this.renderItem = renderItem;
        this.itemHeight = 200;
        this.buffer = 5;
        this.scrollTop = 0;
        
        this.init();
    }
    
    init() {
        const observer = new IntersectionObserver(
            (entries) => this.handleIntersection(entries),
            { root: this.container, threshold: 0 }
        );
        
        this.container.addEventListener('scroll', () => this.onScroll());
        this.observer = observer;
        this.render();
    }
    
    onScroll() {
        this.scrollTop = this.container.scrollTop;
        this.render();
    }
    
    render() {
        const startIndex = Math.floor(this.scrollTop / this.itemHeight);
        const visibleCount = Math.ceil(this.container.clientHeight / this.itemHeight);
        const start = Math.max(0, startIndex - this.buffer);
        const end = Math.min(
            this.getImages().length,
            startIndex + visibleCount + this.buffer
        );
        
        const images = this.getImages().slice(start, end);
        
        this.container.innerHTML = images.map((img, i) => 
            this.renderItem(img, start + i)
        ).join(');
        
        // 观察新出现的图片
        this.container.querySelectorAll('img[data-src]').forEach(img => {
            this.observer.observe(img);
        });
    }
    
    handleIntersection(entries) {
        entries.forEach(entry => {
            if (entry.isIntersecting) {
                const img = entry.target;
                if (img.dataset.src) {
                    img.src = img.dataset.src;
                    img.removeAttribute('data-src');
                    this.observer.unobserve(img);
                }
            }
        });
    }
}
```

## 图片 CDN

### 使用 Cloudinary

```javascript
// Cloudinary URL 构建
const cloudinaryUrl = (publicId, options = {}) => {
    const {
        width,
        height,
        format = 'auto',
        quality = 'auto',
        crop = 'fill',
        gravity = 'auto'
    } = options;
    
    const transforms = [
        `w_${width}`,
        `h_${height}`,
        `c_${crop}`,
        `g_${gravity}`,
        `f_${format}`,
        `q_${quality}`
    ].join(',');
    
    return `https://res.cloudinary.com/demo/image/upload/${transforms}/${publicId}`;
};

// 使用示例
const src = cloudinaryUrl('sample', {
    width: 800,
    height: 600,
    format: 'webp'
});

// <img src="https://res.cloudinary.com/demo/image/upload/w_800,h_600,c_fill,g_auto,f_webp,q_auto/sample">
```

### 自建图片服务

```javascript
// Express + Sharp 图片服务
const express = require('express');
const sharp = require('sharp');
const fs = require('fs');
const path = require('path');

const app = express();

// 图片转换中间件
app.get('/image/:size/:filename', async (req, res) => {
    const { size, filename } = req.params;
    const [width, height] = size.split('x').map(Number);
    
    const originalPath = path.join(__dirname, 'images', filename);
    const cachePath = path.join(__dirname, 'cache', `${size}_${filename}`);
    
    // 检查缓存
    if (fs.existsSync(cachePath)) {
        return res.sendFile(cachePath);
    }
    
    try {
        await sharp(originalPath)
            .resize(width, height, {
                fit: 'cover',
                position: 'center'
            })
            .webp({ quality: 80 })
            .toFile(cachePath);
        
        res.sendFile(cachePath);
    } catch (error) {
        res.status(404).send('Image not found');
    }
});

// 响应式图片生成
app.get('/responsive/:filename', async (req, res) => {
    const { filename } = req.params;
    const originalPath = path.join(__dirname, 'images', filename);
    const sizes = [320, 640, 960, 1280];
    
    const srcset = await Promise.all(
        sizes.map(async (size) => {
            const outputPath = path.join(__dirname, 'cache', `r_${size}_${filename}`);
            
            if (!fs.existsSync(outputPath)) {
                await sharp(originalPath)
                    .resize(size)
                    .webp({ quality: 80 })
                    .toFile(outputPath);
            }
            
            return `${outputPath} ${size}w`;
        })
    );
    
    res.json({ srcset: srcset.join(', ') });
});

app.listen(3000);
```

## CSS Sprite 和图标

### SVG Sprite

```html
<!-- SVG Sprite 使用 -->
<svg class="icon" aria-hidden="true">
    <use href="#icon-name"></use>
</svg>

<!-- 内联 SVG Sprite -->
<svg xmlns="http://www.w3.org/2000/svg" style="display:none">
    <symbol id="icon-home" viewBox="0 0 24 24">
        <path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/>
    </symbol>
    <symbol id="icon-settings" viewBox="0 0 24 24">
        <path d="M19.14 12.94c.04-.31.06-.63.06-.94 0-.31-.02-.63-.06-.94l2.03-1.58c.18-.14.23-.41.12-.61l-1.92-3.32c-.12-.22-.37-.29-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54c-.04-.24-.24-.41-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96c-.22-.08-.47 0-.59.22L2.74 8.87c-.12.21-.08.47.12.61l2.03 1.58c-.04.31-.06.63-.06.94s.02.63.06.94l-2.03 1.58c-.18.14-.23.41-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61l-2.01-1.58zM12 15.6c-1.98 0-3.6-1.62-3.6-3.6s1.62-3.6 3.6-3.6 3.6 1.62 3.6 3.6-1.62 3.6-3.6 3.6z"/>
    </symbol>
</svg>
```

### CSS 雪碧图

```css
/* CSS Sprite 示例 */
.icon {
    background-image: url('sprite.png');
    display: inline-block;
}

.icon-home {
    width: 24px;
    height: 24px;
    background-position: 0 0;
}

.icon-settings {
    width: 24px;
    height: 24px;
    background-position: -24px 0;
}

.icon-user {
    width: 24px;
    height: 24px;
    background-position: -48px 0;
}

/* 2倍图雪碧图 */
@media (-webkit-min-device-pixel-ratio: 2), (min-resolution: 192dpi) {
    .icon {
        background-image: url('sprite@2x.png');
        background-size: 100px 50px;
    }
}
```

## 最佳实践

### 图片优化清单

```javascript
const imageOptimizationChecklist = {
    // 格式选择
    formatSelection: [
        '照片使用 WebP/AVIF',
        '图标使用 SVG',
        '透明背景使用 PNG/WebP',
        '简单图形使用 SVG'
    ],
    
    // 压缩
    compression: [
        'JPEG 质量 75-85%',
        'PNG 使用无损压缩',
        'WebP 质量 75-85%',
        '渐进式 JPEG'
    ],
    
    // 响应式
    responsive: [
        '使用 srcset',
        '使用 picture 元素',
        '预加载 LCP 图片',
        '懒加载非关键图片'
    ],
    
    // CDN
    cdn: [
        '使用 CDN 分发',
        '设置合理的缓存策略',
        '启用 HTTP/2',
        '考虑 HTTP/3'
    ],
    
    // 加载
    loading: [
        '首屏图片预加载',
        '其他图片懒加载',
        'CSS 背景图延迟加载',
        '图片占位符'
    ]
};
```

### 性能监控

```javascript
// 使用 Performance API 监控图片加载
const observeImages = () => {
    const observer = new PerformanceObserver((list) => {
        for (const entry of list.getEntries()) {
            if (entry.initiatorType === 'img') {
                console.log({
                    name: entry.name,
                    duration: entry.duration,
                    size: entry.transferSize,
                    type: entry.initiatorType
                });
            }
        }
    });
    
    observer.observe({ entryTypes: ['resource'] });
};

// 计算 LCP 时间
const getLCP = () => {
    return new Promise((resolve) => {
        new PerformanceObserver((entryList) => {
            const entries = entryList.getEntries();
            const lastEntry = entries[entries.length - 1];
            resolve(lastEntry.renderTime || lastEntry.loadTime);
        }).observe({ entryTypes: ['largest-contentful-paint'] });
    });
};
```

## 总结

图片优化是前端性能的关键：

1. **选择合适格式**：WebP 是现代 Web 最佳选择
2. **响应式图片**：根据设备提供合适尺寸
3. **懒加载**：非关键图片延迟加载
4. **CDN 分发**：减少延迟，提升加载速度
5. **持续监控**：关注核心指标，持续优化

通过系统性的图片优化策略，可以显著提升页面加载性能和用户体验。
