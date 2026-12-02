<template>
  <svg
    xmlns="http://www.w3.org/2000/svg"
    width="1000"
    height="260"
    viewBox="-100 0 1000 260"
  >
    <defs>
      <linearGradient id="blue" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0" stop-color="#2458cc" />
        <stop offset=".5" stop-color="#123c9c" />
        <stop offset="1" stop-color="#081e58" />
      </linearGradient>
      <linearGradient id="border" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0" stop-color="#89a9ff" />
        <stop offset="1" stop-color="#3869ed" />
      </linearGradient>
      <filter id="glow" x="-30%" y="-30%" width="160%" height="160%">
        <feGaussianBlur stdDeviation="7" />
      </filter>
    </defs>

    <g transform="translate(14 9)">
      <path
        d="M115 6 218 63V179L115 236 12 179V63Z"
        fill="#4678ff"
        filter="url(#glow)"
        id="glow"
      />
      <path
        d="M115 6 218 63V179L115 236 12 179V63Z"
        stroke-width="5"
        stroke-linejoin="round"
        id="transparent"
      />
      <path
        d="M115 21 203 70V171L115 220 27 171V70Z"
        fill="none"
        stroke="#94b2ff"
        stroke-opacity=".25"
        stroke-width="2"
      />
      <path
        d="M62 173V69h26l56 64V69h27v104h-26l-56-64v64Z"
        class="inner-shape"
      />
    </g>

    <text
      x="290"
      y="163"
      font-family="DejaVu Sans, Arial, sans-serif"
      font-size="96"
      font-weight="bold"
      letter-spacing="-5"
    >
      NoverHost
    </text>
  </svg>
</template>

<style scoped>
svg path,
svg text {
  transition:
    fill 300ms ease,
    stroke 300ms ease,
    filter 300ms ease;
}
#transparent {
  fill: transparent;
  stroke: currentColor;
}
#glow {
  opacity: 0;
}
.inner-shape,
text {
  fill: currentColor;
  stroke: none;
}
text {
  stroke: currentColor;
  stroke-width: 2;
  paint-order: stroke fill;
}

.group:hover #transparent {
  fill: url(#blue);
  stroke: url(#border);
}
.group:hover #glow {
  opacity: 0.25;
}
.group:hover .inner-shape {
  fill: #fff;
}
.group:hover text {
  fill: #fff;
  stroke: #071b45;
}
/* I hate writing CSS for SVG hover effects */
</style>
