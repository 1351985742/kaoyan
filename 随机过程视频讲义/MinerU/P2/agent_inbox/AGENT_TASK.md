# Agent Task

Source PDF: `P2-底稿.pdf`
Chapter count: 1

## Work Order

1. Read `queue.json`.
2. Process `chapters/*.md` in ascending `order`.
3. Keep image links pointing to `../images/...`.
4. Write your final office-processing output wherever the user requested.

## Useful Commands

```bash
python3 "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2/tools/agent_queue.py" list "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2"
python3 "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2/tools/agent_queue.py" mark "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2" 1 processing
python3 "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2/tools/agent_queue.py" mark "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2" 1 done
python3 "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2/tools/agent_queue.py" validate "/Users/devilrecal/Downloads/教材/随机过程视频讲义/MinerU/P2"
```
