<template>
  <section class="features-section">
    <div class="feature-block fade-up">
      <div class="feature-text">
        <span class="overline">01. 极致灵活</span>
        <h2>无起订量限制</h2>
        <p>我们打破传统供应链壁垒，一件起订，让创意的落地不再需要高昂的库存成本。真正实现柔性制造与个性化品牌的完美结合。</p>
      </div>
      <div class="feature-visual">
        <img src="/feature1.png" alt="精湛面料工艺" />
      </div>
    </div>
    
    <div class="feature-block reverse fade-up delay-2">
      <div class="feature-text">
        <span class="overline">02. 顶配响应</span>
        <h2>7天极速出货</h2>
        <p>依托智能化数字工厂与高效协作流，我们将从设计到成品的周期压缩至极致，助你快人一步抢占市场先机，快速迭代爆款体验。</p>
      </div>
      <div class="feature-visual">
        <img src="/feature2.png" alt="高端家纺场景" />
      </div>
    </div>
  </section>
</template>

<style scoped>
.features-section {
  padding: calc(var(--space-fluid) * 1.5) var(--space-fluid);
  background-color: var(--c-bg);
  color: var(--c-text-main);
}

.feature-block {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--space-fluid);
  align-items: center;
  margin-bottom: calc(var(--space-fluid) * 2);
}

.feature-block.reverse {
  grid-template-columns: 1fr 1fr;
}

.feature-block.reverse .feature-text {
  order: 2;
}

.feature-block.reverse .feature-visual {
  order: 1;
}

.feature-text {
  padding: 0 5%;
}

.overline {
  display: block;
  font-size: var(--text-sm);
  color: var(--c-primary);
  font-weight: 600;
  letter-spacing: 0.1em;
  margin-bottom: var(--space-4);
}

.feature-text h2 {
  font-size: var(--text-4xl);
  margin-bottom: var(--space-6);
  letter-spacing: 0.02em;
}

.feature-text p {
  font-size: var(--text-lg);
  color: var(--c-text-muted);
  line-height: 1.8;
  max-width: 500px;
}

.feature-visual {
  position: relative;
  aspect-ratio: 4 / 5;
  overflow: hidden;
}

.feature-visual img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.8s var(--ease-out-expo);
}

.feature-visual:hover img {
  transform: scale(1.03);
}

@media (max-width: 900px) {
  .feature-block, .feature-block.reverse {
    grid-template-columns: 1fr;
    gap: var(--space-8);
    margin-bottom: var(--space-fluid);
  }
  
  .feature-block.reverse .feature-text {
    order: 1;
  }
  
  .feature-block.reverse .feature-visual {
    order: 2;
  }

  .feature-text {
    padding: 0;
  }
}
</style>
