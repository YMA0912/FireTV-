package com.example.firetvtest

import android.app.Activity
import android.content.Context
import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Paint
import android.os.Bundle
import android.view.KeyEvent
import android.view.View

class MainActivity : Activity() {
    private lateinit var testView: TestPatternView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        testView = TestPatternView(this)
        setContentView(testView)
    }

    override fun onKeyDown(keyCode: Int, event: KeyEvent?): Boolean {
        when (keyCode) {
            KeyEvent.KEYCODE_DPAD_RIGHT, KeyEvent.KEYCODE_DPAD_CENTER, KeyEvent.KEYCODE_ENTER -> {
                testView.nextPattern()
                return true
            }
            KeyEvent.KEYCODE_DPAD_LEFT -> {
                testView.prevPattern()
                return true
            }
        }
        return super.onKeyDown(keyCode, event)
    }
}

class TestPatternView(context: Context) : View(context) {
    private var patternIndex = 0
    private val totalPatterns = 7
    private val paint = Paint()

    fun nextPattern() {
        patternIndex = (patternIndex + 1) % totalPatterns
        invalidate()
    }

    fun prevPattern() {
        patternIndex = (patternIndex - 1 + totalPatterns) % totalPatterns
        invalidate()
    }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        val w = width.toFloat()
        val h = height.toFloat()

        when (patternIndex) {
            0 -> { // カラーバー
                val colors = intArrayOf(
                    Color.WHITE, Color.YELLOW, Color.CYAN, Color.GREEN,
                    Color.MAGENTA, Color.RED, Color.BLUE
                )
                val barWidth = w / colors.size
                for (i in colors.indices) {
                    paint.color = colors[i]
                    canvas.drawRect(i * barWidth, 0f, (i + 1) * barWidth, h, paint)
                }
            }
            1 -> { // グリッド線
                canvas.drawColor(Color.BLACK)
                paint.color = Color.WHITE
                paint.strokeWidth = 2f
                val step = 100f
                var x = 0f
                while (x <= w) {
                    canvas.drawLine(x, 0f, x, h, paint)
                    x += step
                }
                var y = 0f
                while (y <= h) {
                    canvas.drawLine(0f, y, w, y, paint)
                    y += step
                }
            }
            2 -> canvas.drawColor(Color.RED)
            3 -> canvas.drawColor(Color.GREEN)
            4 -> canvas.drawColor(Color.BLUE)
            5 -> canvas.drawColor(Color.WHITE)
            6 -> canvas.drawColor(Color.BLACK)
        }
    }
}
